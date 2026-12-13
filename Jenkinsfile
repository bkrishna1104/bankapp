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

    }
}