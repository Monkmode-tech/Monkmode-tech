# Hi, I'm Caleb Tetteh 👋

**Fullstack Engineer at Verizon · Cloud Engineering, Architecture & Security · M.S. Cloud Computing (UMGC, May 2027) · B.S. Computer Science (Georgia Tech)**

I'm a cloud-focused full stack engineer who builds reliable, scalable systems that protect sensitive data and keep costs predictable.
  
For over two years, I've worked across both sides of the **Verizon Family app**: the native Android client and the AWS microservices behind it. On the backend, I've delivered real-time messaging and pet-tracking services with **99.99% notification delivery success** and an upsell promotion service that responds in **under 80 milliseconds**. On Android, I helped raise the app to a **99.99% crash-free rate** and built in-app analytics that improved user retention by 15%.
  
Through my M.S. in Cloud Computing at UMGC, I design and deploy resilient cloud infrastructures on AWS and Azure using Terraform. In this portfolio I design and build cloud systems on AWS and Azure that are **secure by default, and cheap to run.**

---

## 📝 In plain terms

Every project below solves a real business problem: staying online when a data center fails, keeping
patient and payroll data private, connecting two cloud providers safely, shipping software without
shipping vulnerabilities. Each repository opens with a **2-minute plain-language summary** for
hiring managers, followed by the technical depth engineers look for.

## 📍 Start here, by role

| If you're hiring a… | Look at these first |
|---|---|
| **Cloud Solutions Architect / Cloud Architect** | [Architecture casebook](https://github.com/Monkmode-tech/cloud-architecture-casebook) · [Multi-region DR](https://github.com/Monkmode-tech/aws-multi-region-dr) · [AWS ↔ Azure hybrid network](https://github.com/Monkmode-tech/aws-azure-hybrid-network) |
| **Cloud Engineer** | [Secure three-tier platform](https://github.com/Monkmode-tech/aws-secure-three-tier-platform) · [Event-driven timesheet & payroll](https://github.com/Monkmode-tech/serverless-event-driven-timesheet) · [Hybrid network](https://github.com/Monkmode-tech/aws-azure-hybrid-network) |
| **Cloud DevOps / Platform Engineer** | [EKS DevSecOps pipeline](https://github.com/Monkmode-tech/eks-devsecops-pipeline) · [Event-driven timesheet](https://github.com/Monkmode-tech/serverless-event-driven-timesheet) · [Multi-region DR](https://github.com/Monkmode-tech/aws-multi-region-dr) |
| **Cloud Security / Security Engineer** | [Security guardrails & detection](https://github.com/Monkmode-tech/aws-security-guardrails-detection) · [EKS DevSecOps pipeline](https://github.com/Monkmode-tech/eks-devsecops-pipeline) · [Secure three-tier platform](https://github.com/Monkmode-tech/aws-secure-three-tier-platform) |

## 📁 Projects

| Project | The business problem it solves | Highlights |
|---|---|---|
| [**aws-secure-three-tier-platform**](https://github.com/Monkmode-tech/aws-secure-three-tier-platform) | A public website that stays up under traffic spikes and attacks | ECS Fargate autoscaling on requests + CPU, WAF, private data tier, KMS, load test, $50 budget guardrail |
| [**aws-azure-hybrid-network**](https://github.com/Monkmode-tech/aws-azure-hybrid-network) | Two clouds talking privately and surviving a link failure | IPsec VPN, BGP over APIPA, no public IPs anywhere, 11-check validation incl. packet capture |
| [**aws-multi-region-dr**](https://github.com/Monkmode-tech/aws-multi-region-dr) | Staying online when an entire AWS region fails | Route 53 health-checked failover, DynamoDB global tables, cross-region backups with Vault Lock, game day that measures RTO/RPO |
| [**aws-security-guardrails-detection**](https://github.com/Monkmode-tech/aws-security-guardrails-detection) | Catching and auto-fixing risky changes before they become breaches | 14 CIS detections, GuardDuty, Security Hub, auto-remediation Lambdas, ABAC for health data, attack simulations |
| [**eks-devsecops-pipeline**](https://github.com/Monkmode-tech/eks-devsecops-pipeline) | Shipping containers fast without shipping vulnerabilities | Trivy gate, SBOM, cosign keyless signing, Kyverno admission policies, Argo CD GitOps, SHA-pinned actions |
| [**serverless-event-driven-timesheet**](https://github.com/Monkmode-tech/serverless-event-driven-timesheet) | Correct, confidential payroll that never double-counts | Cognito RBAC, transactional outbox via EventBridge Pipes, exactly-once consumers, Step Functions payroll, ≈ $3/month |
| [**cloud-architecture-casebook**](https://github.com/Monkmode-tech/cloud-architecture-casebook) | Making architecture decisions leadership can trust | 7 case studies; executable TCO, availability and security-ROI models; Well-Architected self-review |

## ⚙️ How I work

- **Security is the default.** Keyless CI (OIDC), customer-managed keys, least-privilege roles, and
  every scanner exception justified in writing.
- **Cost is a design input.** Every repository documents what it costs to run; serverless designs run for a few dollars a month.
- **Fix, don't suppress.** When my own pipeline's scanner found vulnerabilities, I upgraded the
  framework (Spring Boot 3.5 → 4.0) rather than adding an ignore rule.
- **Write it down.** Runbooks, architecture decision records and honest "what I'd do differently" sections.

## 🛠️ Tools I use

![AWS](https://img.shields.io/badge/AWS-232F3E?logo=amazonwebservices&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?logo=microsoftazure&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?logo=terraform&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)
![Argo CD](https://img.shields.io/badge/Argo%20CD-EF7B4D?logo=argo&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?logo=gnubash&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?logo=nodedotjs&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?logo=springboot&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)
![Splunk](https://img.shields.io/badge/Splunk-000000?logo=splunk&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?logo=grafana&logoColor=white)

**AWS services**

<table>
  <tr>
    <td align="center" width="100"><img src="assets/aws-icons/lambda.svg" width="48" height="48" alt="Lambda"><br><sub>Lambda</sub></td>
    <td align="center" width="100"><img src="assets/aws-icons/ec2.svg" width="48" height="48" alt="EC2"><br><sub>EC2</sub></td>
    <td align="center" width="100"><img src="assets/aws-icons/ecs.svg" width="48" height="48" alt="ECS"><br><sub>ECS</sub></td>
    <td align="center" width="100"><img src="assets/aws-icons/fargate.svg" width="48" height="48" alt="Fargate"><br><sub>Fargate</sub></td>
    <td align="center" width="100"><img src="assets/aws-icons/eks.svg" width="48" height="48" alt="EKS"><br><sub>EKS</sub></td>
    <td align="center" width="100"><img src="assets/aws-icons/vpc.svg" width="48" height="48" alt="VPC"><br><sub>VPC</sub></td>
  </tr>
  <tr>
    <td align="center" width="100"><img src="assets/aws-icons/elb.svg" width="48" height="48" alt="Elastic Load Balancing"><br><sub>Elastic Load Balancing</sub></td>
    <td align="center" width="100"><img src="assets/aws-icons/route53.svg" width="48" height="48" alt="Route 53"><br><sub>Route 53</sub></td>
    <td align="center" width="100"><img src="assets/aws-icons/api-gateway.svg" width="48" height="48" alt="API Gateway"><br><sub>API Gateway</sub></td>
    <td align="center" width="100"><img src="assets/aws-icons/site-to-site-vpn.svg" width="48" height="48" alt="Site-to-Site VPN"><br><sub>Site-to-Site VPN</sub></td>
    <td align="center" width="100"><img src="assets/aws-icons/eventbridge.svg" width="48" height="48" alt="EventBridge"><br><sub>EventBridge</sub></td>
    <td align="center" width="100"><img src="assets/aws-icons/step-functions.svg" width="48" height="48" alt="Step Functions"><br><sub>Step Functions</sub></td>
  </tr>
  <tr>
    <td align="center" width="100"><img src="assets/aws-icons/sqs.svg" width="48" height="48" alt="SQS"><br><sub>SQS</sub></td>
    <td align="center" width="100"><img src="assets/aws-icons/sns.svg" width="48" height="48" alt="SNS"><br><sub>SNS</sub></td>
    <td align="center" width="100"><img src="assets/aws-icons/kinesis.svg" width="48" height="48" alt="Kinesis"><br><sub>Kinesis</sub></td>
    <td align="center" width="100"><img src="assets/aws-icons/dynamodb.svg" width="48" height="48" alt="DynamoDB"><br><sub>DynamoDB</sub></td>
    <td align="center" width="100"><img src="assets/aws-icons/rds.svg" width="48" height="48" alt="RDS"><br><sub>RDS</sub></td>
    <td align="center" width="100"><img src="assets/aws-icons/s3.svg" width="48" height="48" alt="S3"><br><sub>S3</sub></td>
  </tr>
  <tr>
    <td align="center" width="100"><img src="assets/aws-icons/backup.svg" width="48" height="48" alt="AWS Backup"><br><sub>AWS Backup</sub></td>
    <td align="center" width="100"><img src="assets/aws-icons/iam.svg" width="48" height="48" alt="IAM"><br><sub>IAM</sub></td>
    <td align="center" width="100"><img src="assets/aws-icons/iam-identity-center.svg" width="48" height="48" alt="IAM Identity Center"><br><sub>IAM Identity Center</sub></td>
    <td align="center" width="100"><img src="assets/aws-icons/cognito.svg" width="48" height="48" alt="Cognito"><br><sub>Cognito</sub></td>
    <td align="center" width="100"><img src="assets/aws-icons/kms.svg" width="48" height="48" alt="KMS"><br><sub>KMS</sub></td>
    <td align="center" width="100"><img src="assets/aws-icons/waf.svg" width="48" height="48" alt="WAF"><br><sub>WAF</sub></td>
  </tr>
  <tr>
    <td align="center" width="100"><img src="assets/aws-icons/guardduty.svg" width="48" height="48" alt="GuardDuty"><br><sub>GuardDuty</sub></td>
    <td align="center" width="100"><img src="assets/aws-icons/security-hub.svg" width="48" height="48" alt="Security Hub"><br><sub>Security Hub</sub></td>
    <td align="center" width="100"><img src="assets/aws-icons/cloudtrail.svg" width="48" height="48" alt="CloudTrail"><br><sub>CloudTrail</sub></td>
    <td align="center" width="100"><img src="assets/aws-icons/config.svg" width="48" height="48" alt="Config"><br><sub>Config</sub></td>
    <td align="center" width="100"><img src="assets/aws-icons/cloudwatch.svg" width="48" height="48" alt="CloudWatch"><br><sub>CloudWatch</sub></td>
    <td align="center" width="100"><img src="assets/aws-icons/x-ray.svg" width="48" height="48" alt="X-Ray"><br><sub>X-Ray</sub></td>
  </tr>
</table>

**Azure:** VNet, VPN Gateway, NSG, Entra ID · **Security:** Trivy, checkov, tflint, gitleaks, CodeQL, cosign, Kyverno

## 📜 Certifications

Preparing, in this order: **AWS Solutions Architect – Associate** → **HashiCorp Terraform Associate** →
**AWS Security – Specialty**. Each project's README maps its work to the exam domains it exercises.

## 💼 Experience

*Full details are in my resume, available on request: tettehcaleb@gmail.com*

### Fullstack Engineer · Verizon (Galileo Team)
*June 2024 – Present*

`AWS Lambda` `Amazon SQS` `Amazon SNS` `Amazon Kinesis` `Amazon EC2` `Amazon DynamoDB` `Node.js` `Spring Boot` `Kotlin` `Android` `MongoDB` `PubNub` `Splunk` `MySQL` `JavaScript` 

---

### Cloud Engineer Intern · ATPCO
*December 2023 – June 2024*

`Amazon EC2` `GitHub Actions` `Python` `Flask` `React` `JavaScript` `Linux`

---

### Software Engineer Intern · Strava (API & Platform Team)
*June – August 2023*

`Scala` `GraphQL` `React` `Docker` `Kubernetes` `AWS` `Prometheus` `Grafana`

---

### Software Engineer Intern · Honeywell (Connected Aero & Defense)
*August – December 2022*

`TypeScript` `NestJS` `React` `Docker` `Kubernetes` `SQL` `AWS`

## 🎓 Education

- **M.S. Cloud Computing**, University of Maryland Global Campus (May 2027). The projects above grew out of this coursework.
- **B.S. Computer Science**, Georgia Institute of Technology (May 2024)

📫 tettehcaleb@gmail.com · [LinkedIn](https://linkedin.com/in/calebtetteh/)
