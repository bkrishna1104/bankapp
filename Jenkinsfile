pipeline {
    agent any

    tools {
        maven 'maven'
        jdk 'jdk21'
    }

    environment {
        // Force JDK 21 even if a global JAVA_HOME points to an older JDK
        JAVA_HOME = '/usr/lib/jvm/java-21-openjdk-amd64'
        PATH      = "/usr/lib/jvm/java-21-openjdk-amd64/bin:${env.PATH}"
        AWS_REGION        = "us-east-1"
        ECR_REGISTRY      = "175157388210.dkr.ecr.us-east-1.amazonaws.com"

        IMAGE_TAG         = "${BUILD_NUMBER}"           // Use build number as version
        BACKEND_IMAGE     = "bank-backend"
        FRONTEND_IMAGE    = "bank-frontend"
        BACKEND_FULL      = "${ECR_REGISTRY}/${BACKEND_IMAGE}:${IMAGE_TAG}"
        FRONTEND_FULL     = "${ECR_REGISTRY}/${FRONTEND_IMAGE}:${IMAGE_TAG}"
    }

    stages {
        stage('CheckOut from Git') {
            steps {
                git branch: 'prod', url: 'https://github.com/bkrishna1104/bankapp.git'
            }
        }

        stage('Verify Java & Maven') {
            steps {
                sh '''
                    echo "NODE: $NODE_NAME"
                    echo "JAVA_HOME: $JAVA_HOME"
                    java -version
                    mvn -v
                '''
            }
        }

        stage('Maven Compile') {
            steps {
                echo "This is Maven Compile Stage"
                dir('backend') {
                    sh 'mvn -B compile'
                }
            }
        }

        stage('Maven Test') {
            steps {
                echo "This is Maven Test Stage"
                dir('backend') {
                    sh 'mvn -B test'
                }
            }
            post {
                always {
                    junit allowEmptyResults: true, testResults: '**/target/surefire-reports/*.xml'
                }
            }
        }

        stage('Frontend Test') {
            steps {
                echo "This is Frontend NODEJS Test Stage"
                dir('frontend') {
                    sh 'npm install'
                    sh 'npm test'
                }
            }
        }

        stage('File System Scan By Trivy') {
            steps {
                echo "Trivy Scan Started"
                sh 'trivy fs --format table --output trivy-fs-report.txt --severity HIGH,CRITICAL .'
            }
            post {
                always {
                    archiveArtifacts artifacts: 'trivy-fs-report.txt', allowEmptyArchive: true
                }
            }
        }

        stage('Sonar Analysis and Quality Gate') {
            environment {
                SCANNER_HOME = tool 'sonarscanner'
            }
            steps {
                withSonarQubeEnv('sonarserver') { // Name configured in Jenkins System Config
                    sh '''
                        $SCANNER_HOME/bin/sonar-scanner \
                            -Dsonar.organization=bkrishna11 \
                            -Dsonar.projectKey=bkrishna11_novabank \
                            -Dsonar.projectName=novabank \
                            -Dsonar.sources=backend/src/main/java,frontend/server.js,frontend/public \
                            -Dsonar.tests=backend/src/test/java \
                            -Dsonar.java.binaries=backend/target/classes \
                            -Dsonar.exclusions=**/node_modules/**,**/trivy-*.txt \
                            -Dsonar.qualitygate.wait=true \
                            -Dsonar.qualitygate.timeout=60
                    '''
                }
            }
        }

        stage('Maven Package') {
            steps {
                echo "This is Maven Package Stage"
                dir('backend') {
                    sh 'mvn -B package -DskipTests'
                }
            }
        }
        stage('Docker Build') {
            steps {
                echo "Docker Build Started"
                sh '''
                    docker build --pull -t ${BACKEND_IMAGE}:${IMAGE_TAG}  backend
                    docker build --pull -t ${FRONTEND_IMAGE}:${IMAGE_TAG} frontend
                '''
            }
        }
      stage('Image Scan By Trivy') {
            // Fails the build only on CRITICAL vulnerabilities that have a fix available
            steps {
                echo "Trivy Image Scan Started"
                sh '''
                    for IMAGE in ${BACKEND_IMAGE}:${IMAGE_TAG} ${FRONTEND_IMAGE}:${IMAGE_TAG}; do
                        trivy image --no-progress --severity HIGH,CRITICAL --exit-code 0 $IMAGE
                        trivy image --no-progress --severity CRITICAL --ignore-unfixed --exit-code 1 $IMAGE
                    done
                '''
            }
        }

        stage('AWS Login to ECR') {
            steps {
                withCredentials([[$class: 'AmazonWebServicesCredentialsBinding', credentialsId: 'aws-creds']]) {
                    echo "AWS ECR Login Started"
                    sh '''
                        aws ecr get-login-password --region $AWS_REGION | \
                            docker login --username AWS --password-stdin $ECR_REGISTRY

                        # Create the ECR repositories the first time
                        for REPO in ${BACKEND_IMAGE} ${FRONTEND_IMAGE}; do
                            aws ecr describe-repositories --repository-names $REPO --region $AWS_REGION >/dev/null 2>&1 || \
                                aws ecr create-repository --repository-name $REPO --region $AWS_REGION
                        done
                    '''
                }
            }
        }

        stage('Docker Push to ECR') {
            steps {
                echo "Docker Push Started"
                sh '''
                    docker tag ${BACKEND_IMAGE}:${IMAGE_TAG}  ${BACKEND_FULL}
                    docker tag ${FRONTEND_IMAGE}:${IMAGE_TAG} ${FRONTEND_FULL}
                    docker push ${BACKEND_FULL}
                    docker push ${FRONTEND_FULL}
                '''
            }
        }

        stage('Kubernetes Deployment') {
            environment {
                EKS_CLUSTER   = "demoeks"
                K8S_NAMESPACE = "bank"
            }
            steps {
                withCredentials([[$class: 'AmazonWebServicesCredentialsBinding', credentialsId: 'aws-creds']]) {
                    script {
                        echo "AWS Login to EKS Started"
                        sh 'aws eks update-kubeconfig --region $AWS_REGION --name $EKS_CLUSTER'

                        echo "Namespace and database (safe to re-apply)"
                        sh '''
                            kubectl apply -f k8s-simple/1-namespace.yaml
                            kubectl apply -f k8s-simple/2-database.yaml
                        '''

                        // Backend and frontend: update the image if the app exists, otherwise create it
                        def apps = [
                            [name: 'backend',  file: 'k8s-simple/3-backend.yaml',  image: env.BACKEND_FULL],
                            [name: 'frontend', file: 'k8s-simple/4-frontend.yaml', image: env.FRONTEND_FULL]
                        ]
                        for (app in apps) {
                            def output = sh(
                                script: "kubectl get deployment ${app.name} -n ${env.K8S_NAMESPACE} --ignore-not-found",
                                returnStdout: true
                            ).trim()

                            if (output != "") {
                                echo "Deployment ${app.name} exists. Performing rolling update with new image: ${env.IMAGE_TAG}"
                                sh "kubectl set image deployment/${app.name} ${app.name}=${app.image} -n ${env.K8S_NAMESPACE}"
                            } else {
                                echo "Deployment ${app.name} not found. Creating it from ${app.file}"
                                sh """
                                    sed "s#image: .*bank-${app.name}.*#image: ${app.image}#" ${app.file} > tmp-${app.name}.yaml
                                    kubectl apply -f tmp-${app.name}.yaml
                                """
                            }
                        }

                        echo "Waiting for the new pods to be ready"
                        sh '''
                            # In-cluster PostgreSQL only; skipped when the database is Amazon RDS
                            if kubectl -n $K8S_NAMESPACE get deployment postgres >/dev/null 2>&1; then
                                kubectl -n $K8S_NAMESPACE rollout status deployment/postgres --timeout=180s
                            fi
                            kubectl -n $K8S_NAMESPACE rollout status deployment/backend  --timeout=300s
                            kubectl -n $K8S_NAMESPACE rollout status deployment/frontend --timeout=180s
                            echo "App URL: http://$(kubectl -n $K8S_NAMESPACE get svc frontend -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')"
                        '''
                    }
                }
            }
        }


    }
}