# NovaBank on Amazon EKS

| Part | Tech | Folder |
|------|------|--------|
| Frontend | Node.js 24 + Express (port 3000) | `frontend/` |
| Backend | Java 21 + Spring Boot 4.1 (port 8080) | `backend/` |
| Database | Amazon RDS for PostgreSQL 16 | created in the AWS console (below) |
| Kubernetes | 4 simple manifests | `k8s-simple/` |
| CI/CD | Jenkins: test, Sonar, Trivy, build, push to ECR, deploy to EKS | `Jenkinsfile` |

AWS: region `us-east-1`, account `175157388210`, EKS cluster `demoeks`, ECR repositories `bank-backend` and `bank-frontend`.

## 1. Create the database in Amazon RDS

**1.1 Find the cluster's network**

```bash
aws eks describe-cluster --name demoeks --region us-east-1 \
  --query 'cluster.resourcesVpcConfig.{VPC:vpcId,ClusterSG:clusterSecurityGroupId}' --output table
```
Note the VPC (`vpc-...`) and ClusterSG (`sg-...`).

**1.2 Create the database.** RDS console, region US East (N. Virginia) → Databases → Create database:

| Setting | Value |
|---|---|
| Creation method | Standard create |
| Engine | PostgreSQL, latest 16.x |
| Template | Dev/Test (or Free tier/Sandbox) |
| Availability | Single DB instance |
| DB instance identifier | `novabank-db` |
| Master username | `bank` |
| Credentials management | Self managed; set a password (letters and digits) and write it down |
| Instance class | `db.t4g.micro` (or `db.t3.micro`) |
| Storage | gp3, 20 GiB |
| Compute resource | Don't connect to an EC2 compute resource |
| VPC | the VPC from 1.1 |
| DB subnet group | Automatic setup / Create new |
| Public access | No |
| VPC security group | Create new: `novabank-rds-sg` |
| Additional configuration → Initial database name | `bank` (required) |

Create database, wait until the status is **Available**, then copy the **Endpoint** from the **Connectivity & security** tab.

**1.3 Allow the cluster to connect.** Click `novabank-rds-sg` → Inbound rules → Edit inbound rules → remove existing rules → Add rule: Type **PostgreSQL**, Source **Custom** = the ClusterSG from 1.1 → Save rules.

**1.4 Put the database details in the manifests**

| File | Set |
|---|---|
| `k8s-simple/2-database.yaml` | `POSTGRES_PASSWORD` = the RDS master password |
| `k8s-simple/3-backend.yaml` | `DB_HOST` = the RDS endpoint |

**1.5 Optional: test the connection from inside the cluster**

```bash
kubectl run pg-test --rm -i --restart=Never --image=postgres:16-alpine --env PGPASSWORD='<password>' -- \
  psql "host=<rds-endpoint> user=bank dbname=bank sslmode=require" -c "SELECT version();"
```

The tables and dummy data (8 accounts, 105 transactions) are created automatically by the backend (Flyway) the first time it starts. Do not load them by hand.

## 2. Before the first Jenkins build

- ECR repositories `bank-backend` and `bank-frontend` exist in us-east-1.
- Jenkins credential `aws-creds` holds the keys of IAM user `mine-jenkins`.
- `mine-jenkins` has an EKS access entry on `demoeks` with `AmazonEKSClusterAdminPolicy`.
- Jenkins tools: Maven `maven`, JDK `jdk21`, SonarQube Scanner `sonarscanner`; SonarQube server `sonarserver`.

Push to the `prod` branch and run the job. The deploy stage prints the app URL.

## 3. Check it

```bash
aws eks update-kubeconfig --region us-east-1 --name demoeks
kubectl -n bank get pods,svc
kubectl -n bank logs deploy/backend | grep -i migrat     # "Successfully applied 2 migrations"
```

## Using the in-cluster database instead of RDS

Copy both files from `k8s-incluster-db/` over the ones in `k8s-simple/`. This needs the EBS CSI driver add-on on the cluster.

## Clean up

```bash
kubectl delete namespace bank
```
Then delete `novabank-db` in the RDS console (it bills hourly) and the two ECR repositories.
