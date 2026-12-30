# LLM Gateway: LiteLLM on AWS

**English** | [Português](README.pt-BR.md)

## Table of Contents

- [Project Overview](#project-overview)
- [Architecture](#architecture)
- [How to Deploy](#how-to-deploy)
- [Configuration Variables](#configuration-variables)
- [Cost](#cost)
   - [Sample Cost Tables](#sample-cost-tables)
- [Security](#security)
- [Notices](#notices)
- [References](#references)

## Project Overview

This project provides a simple Terraform deployment of [LiteLLM](https://github.com/BerriAI/litellm) on Amazon Elastic Kubernetes Service (EKS). The code for Amazon Elastic Container Service (ECS) is still being tested. It comes preconfigured with defaults that let most users get started with LiteLLM quickly. It is based on the [Guidance for Multi-Provider Generative AI Gateway on AWS](https://aws-solutions-library-samples.github.io/ai-ml/guidance-for-multi-provider-generative-ai-gateway-on-aws.html) and is a simplified version of that project.

It also adds features on top of LiteLLM, such as an AWS Bedrock interface (instead of the default OpenAI interface), support for AWS Bedrock Managed Prompts, chat history, and support for Okta OAuth 2.0 JWT token authentication.

LiteLLM provides a consistent interface to all LLM providers, so you do not need to change your code to try different models. It lets you centrally manage and track LLM usage across your company by user, team and API key. You can set budgets and rate limits, restrict access to specific models, and configure retry and fallback routing across providers. It offers cost-saving features such as prompt caching, and security features such as support for AWS Bedrock Guardrails across all LLM providers. Finally, it includes a UI where administrators can set up users and teams, and where users can generate their API keys and test different LLMs in a chat interface.

## Architecture

![ECS and EKS reference architecture diagram](./media/Gateway-Architecture-with-CloudFront.png)

### Architecture steps

1. Users and client applications access the LiteLLM gateway proxy API through an address registered in a DNS service, such as [Amazon Route 53](https://aws.amazon.com/route53/). You can optionally use an [Amazon CloudFront](https://aws.amazon.com/cloudfront/) distribution, protected against common web exploits and bots by [AWS Web Application Firewall (WAF)](https://aws.amazon.com/waf/).
2. AWS WAF forwards requests to the [Application Load Balancer (ALB)](https://aws.amazon.com/elasticloadbalancing/application-load-balancer/), which automatically distributes incoming application traffic to [Amazon Elastic Container Service (ECS)](https://aws.amazon.com/ecs/) tasks or [Amazon Elastic Kubernetes Service (EKS)](https://aws.amazon.com/eks/) pods running the generative AI gateway containers. TLS/SSL encryption protects traffic using a certificate issued by [AWS Certificate Manager (ACM)](https://aws.amazon.com/certificate-manager/).
3. Container images for the API/middleware and LiteLLM applications are built during deployment and pushed to [Amazon Elastic Container Registry (ECR)](http://aws.amazon.com/ecr/). They are used to deploy to Amazon ECS on AWS Fargate or to Amazon EKS clusters, which run these applications as containers in ECS tasks or EKS pods, respectively. LiteLLM provides a unified application interface for configuring and interacting with LLM providers. The API/middleware integrates natively with [Amazon Bedrock](https://aws.amazon.com/bedrock/) to enable features not supported by the [LiteLLM open source project](https://docs.litellm.ai/).
4. Models hosted on [Amazon Bedrock](https://aws.amazon.com/bedrock/), including [Amazon Nova](https://aws.amazon.com/ai/generative-ai/nova/), provide model access, guardrails, prompt caching and routing to enhance the AI gateway, plus additional controls for clients through a unified API. Models deployed on [Amazon SageMaker AI](https://aws.amazon.com/sagemaker-ai/) are also available. [Access to the required Amazon Bedrock models](https://docs.aws.amazon.com/bedrock/latest/userguide/model-access.html) must be properly configured.
5. External model providers (such as OpenAI, Anthropic or Vertex AI) are configured in the LiteLLM Admin UI to make more models available through LiteLLM's unified application interface. You can bring existing third-party provider configurations into the gateway using the LiteLLM APIs.
6. LiteLLM integrates with [Amazon ElastiCache (Redis OSS)](https://aws.amazon.com/elasticache/), [Amazon Relational Database Service (RDS)](https://aws.amazon.com/rds/) and [AWS Secrets Manager](https://aws.amazon.com/secrets-manager/). Amazon ElastiCache enables multi-tenant distribution of application settings and prompt caching. Amazon RDS persists virtual API keys and other LiteLLM configuration settings. Secrets Manager securely stores external model provider credentials and other sensitive settings.
7. LiteLLM and the API/middleware send logs to a dedicated [Amazon S3](https://aws.amazon.com/s3) storage bucket for troubleshooting and access analysis.

### Deployment Scenarios

> **Note:** `RECORD_NAME` works differently on each platform. On EKS, use the full domain name (for example, `genai.example.com`), because it becomes the Ingress host. On ECS, use only the prefix (for example, `genai`), because Terraform appends `HOSTED_ZONE_NAME`. The examples below use the EKS format.

#### Scenario 1: Direct ALB Access (Tested)
```bash
USE_CLOUDFRONT="false"
USE_ROUTE53="true"
PUBLIC_LOAD_BALANCER="true"
HOSTED_ZONE_NAME="example.com"
RECORD_NAME="genai.example.com"
CERTIFICATE_ARN="arn:aws:acm:region:account:certificate/certificate-id"
```

**Why choose this scenario:**
- Lower latency for single-region deployments
- Simplified architecture without CloudFront
- Regional WAF can be applied directly to the ALB
- Cost savings by not using a CloudFront distribution

**Security considerations:**
- Without a CloudFront layer, the ALB is directly exposed to the internet
- WAF protection becomes particularly important
- The ALB security group allows traffic from all IPs (0.0.0.0/0)

**Access URL:** `https://genai.example.com` (points directly to the ALB)

#### Scenario 2: Public with CloudFront (in progress)
```bash
USE_CLOUDFRONT="true"
USE_ROUTE53="false"
PUBLIC_LOAD_BALANCER="true"
```

**Why choose this scenario:**
- Global performance with low-latency access through CloudFront edge locations
- Enhanced security with AWS Shield Standard DDoS protection
- Simplified HTTPS management with the default CloudFront certificate
- Best option for public-facing AI services with a global user base

**Security:**
- CloudFront IP filtering restricts ALB access to CloudFront traffic only
- WAF can be applied at the CloudFront level (requires a global WAF)
- Simpler certificate management using the default CloudFront certificate

**Access URL:** `https://d1234abcdef.cloudfront.net`

#### Scenario 3: Custom Domain with CloudFront (in progress)
```bash
USE_CLOUDFRONT="true"
USE_ROUTE53="true"
PUBLIC_LOAD_BALANCER="true"
HOSTED_ZONE_NAME="example.com"
RECORD_NAME="genai.example.com"
CERTIFICATE_ARN="arn:aws:acm:region:account:certificate/certificate-id"
```

**Why choose this scenario:**
- Brand consistency with your custom domain
- Professional appearance and SEO benefits
- Same global performance and security as Scenario 2

**Additional requirements:**
- Route 53 hosted zone for your domain
- ACM certificate for your domain (must be in us-east-1 for CloudFront)

**Access URL:** `https://genai.example.com`

#### Scenario 4: Private VPC Only
```bash
USE_CLOUDFRONT="false"
USE_ROUTE53="true"
PUBLIC_LOAD_BALANCER="false"
HOSTED_ZONE_NAME="example.internal"  # Often a private .internal domain
RECORD_NAME="genai.example.internal"
CERTIFICATE_ARN="arn:aws:acm:region:account:certificate/certificate-id"
```

**Why choose this scenario:**
- Maximum security for internal enterprise applications
- Complete isolation from the public internet
- Suitable for processing sensitive or proprietary data

**Access methods:**
- VPN connection to the VPC
- AWS Direct Connect
- VPC peering with the corporate network
- Transit Gateway

**Security considerations:**
- No access from the public internet
- The ALB security group allows traffic only from private subnet CIDRs
- Requires network connectivity to the VPC for access

**Access URL:** `https://genai.example.internal` (resolves only within the VPC or connected networks)

## How to Deploy

### Prerequisites

Before running the deployment script, make sure you have installed and configured:

- [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2.html) configured with valid credentials
- [Terraform](https://developer.hashicorp.com/terraform/install) >= 1.3
- [Docker](https://docs.docker.com/get-docker/) running
- [kubectl](https://kubernetes.io/docs/tasks/tools/) (for EKS deployments)
- [yq](https://github.com/mikefarah/yq) >= 4.x
- A valid, unexpired ACM certificate in the deployment region
- A globally unique S3 bucket name for the Terraform state (set in `TERRAFORM_S3_BUCKET_NAME`)

### Deployment Steps

1. Clone the repository and go to the project directory:
```bash
git clone https://github.com/usigler/llm-gateway-public.git
cd llm-gateway-public
```

2. Create the `.env` file from the template:
```bash
cp .env.template .env
```

3. Edit the `.env` file with your environment settings (see [Configuration Variables](#configuration-variables) below).

4. Optionally, create the S3 bucket for the Terraform state. If it does not exist, the deployment script creates it:
```bash
aws s3 mb s3://<TERRAFORM_S3_BUCKET_NAME> --region <your-region>
```

5. Run the deployment script:
```bash
./deploy.sh
```

The script automatically:
- Builds the Docker images and pushes them to ECR
- Creates the AWS infrastructure with Terraform (VPC, EKS/ECS, RDS, Redis, etc.)
- Deploys the Kubernetes manifests (for EKS)
- Configures the AWS Load Balancer Controller and the Ingress

6. For EKS deployments, create the DNS record. Terraform does not create it yet: after the ALB is ready, add a record in your hosted zone that points `RECORD_NAME` to the ALB address. To get the address:
```bash
kubectl get ingress litellm-ingress
```

To redeploy without rebuilding the Docker images:
```bash
./deploy.sh --skip-build
```

### Removing the Deployment

To remove all created resources:
```bash
./undeploy.sh
```

> **Warning:** The script removes all AWS resources it created, including RDS data, and no final database snapshot is taken. Back up your data before running it.

---

## Configuration Variables

All configuration variables are set in the `.env` file at the project root. Each variable is described below.

### General Configuration

| Variable | Description | Example |
|----------|-----------|--------|
| `LITELLM_VERSION` | LiteLLM image version. See the available versions at [pkgs/container/litellm](https://github.com/berriai/litellm/pkgs/container/litellm/versions) | `litellm_stable_release_branch-v1.80.5-stable` |
| `TERRAFORM_S3_BUCKET_NAME` | Name of the S3 bucket that stores the Terraform state. Must be globally unique | `my-tfstate-bucket` |
| `BUILD_FROM_SOURCE` | If `true`, builds the LiteLLM image from source instead of using the prebuilt image | `false` |
| `DEPLOYMENT_PLATFORM` | Container orchestration platform. Values: `EKS` or `ECS` | `EKS` |

### Network and DNS Configuration

| Variable | Description | Example |
|----------|-----------|--------|
| `HOSTED_ZONE_NAME` | Name of the Route 53 hosted zone for the domain | `example.com` |
| `RECORD_NAME` | DNS name of the gateway. Full domain name on EKS; prefix only on ECS | `llm-gw.example.com` (EKS) or `llm-gw` (ECS) |
| `CERTIFICATE_ARN` | ARN of the ACM certificate for HTTPS. Must be valid and in the same region as the deployment | `arn:aws:acm:us-east-1:123456789:certificate/xxx` |
| `USE_ROUTE53` | Enables the Route 53 configuration. The DNS record itself is created only on ECS | `true` or `false` |
| `USE_CLOUDFRONT` | Enables a CloudFront distribution in front of the ALB | `true` or `false` |
| `CLOUDFRONT_PRICE_CLASS` | CloudFront price class. Values: `PriceClass_100`, `PriceClass_200`, `PriceClass_All` | `PriceClass_100` |
| `PUBLIC_LOAD_BALANCER` | If `true`, the ALB is created in public subnets | `true` |
| `CREATE_PRIVATE_HOSTED_ZONE_IN_EXISTING_VPC` | Creates a private hosted zone in an existing VPC when `PUBLIC_LOAD_BALANCER=false` | `false` |

### VPC Configuration

| Variable | Description | Example |
|----------|-----------|--------|
| `VPC_CIDR` | VPC CIDR block. A `/20` is recommended to fit the 6 `/24` subnets | `10.200.192.0/20` |
| `SUBNET_PUBLIC_1_CIDR` | CIDR of public subnet 1 (AZ 1) | `10.200.192.0/24` |
| `SUBNET_PUBLIC_2_CIDR` | CIDR of public subnet 2 (AZ 2) | `10.200.193.0/24` |
| `SUBNET_PRIVATE_1_CIDR` | CIDR of private subnet 1 for the application/EKS (AZ 1) | `10.200.194.0/24` |
| `SUBNET_PRIVATE_2_CIDR` | CIDR of private subnet 2 for the application/EKS (AZ 2) | `10.200.195.0/24` |
| `SUBNET_DB_1_CIDR` | CIDR of isolated private subnet 1 for RDS and Redis (AZ 1) | `10.200.196.0/24` |
| `SUBNET_DB_2_CIDR` | CIDR of isolated private subnet 2 for RDS and Redis (AZ 2) | `10.200.197.0/24` |
| `EXISTING_VPC_ID` | ID of an existing VPC. Leave empty to create a new VPC | `vpc-0abc123` |
| `DISABLE_OUTBOUND_NETWORK_ACCESS` | Disables outbound internet access (no NAT Gateway) | `false` |
| `CREATE_VPC_ENDPOINTS` | Creates VPC endpoints for AWS services (S3, ECR, etc.) | `false` |
| `CREATE_VPC_ENDPOINTS_IN_EXISTING_VPC` | Creates VPC endpoints in an existing VPC | `false` |
| `WAF_ALLOWED_NETWORKS` | Comma-separated list of CIDRs allowed by WAF | `10.0.50.0/24,10.0.0.0/24` |

### EKS Configuration

| Variable | Description | Example |
|----------|-----------|--------|
| `EKS_CLUSTER_VERSION` | Kubernetes version for the EKS cluster | `1.35` |
| `EXISTING_EKS_CLUSTER_NAME` | Name of an existing EKS cluster. Leave empty to create a new one | `` |
| `INSTALL_ADD_ONS_IN_EXISTING_EKS_CLUSTER` | Installs add-ons in an existing EKS cluster | `false` |
| `CPU_ARCHITECTURE` | Node architecture. Values: `x86` or `arm` (Graviton) | `x86` |
| `EKS_ARM_INSTANCE_TYPE` | Instance type for ARM/Graviton nodes | `t4g.medium` |
| `EKS_X86_INSTANCE_TYPE` | Instance type for x86 nodes | `t3.xlarge` |
| `EKS_ARM_AMI_TYPE` | AMI type for ARM nodes. Values: `AL2_ARM_64`, `AL2023_ARM_64_STANDARD` | `AL2023_ARM_64_STANDARD` |
| `EKS_X86_AMI_TYPE` | AMI type for x86 nodes. Values: `AL2_x86_64`, `AL2023_x86_64_STANDARD` | `AL2023_x86_64_STANDARD` |
| `DESIRED_CAPACITY` | Initial number of nodes in the node group | `1` |
| `MIN_CAPACITY` | Minimum number of nodes in the node group | `0` |
| `MAX_CAPACITY` | Maximum number of nodes in the node group | `20` |

### ECS Configuration

| Variable | Description | Example |
|----------|-----------|--------|
| `ECS_PLATFORM_VERSION` | ECS Fargate platform version | `LATEST` |
| `ECS_VCPUS` | Number of vCPUs per ECS task | `4` |
| `ECS_CPU_TARGET_UTILIZATION_PERCENTAGE` | Target CPU utilization percentage for ECS autoscaling | `50` |
| `ECS_MEMORY_TARGET_UTILIZATION_PERCENTAGE` | Target memory utilization percentage for ECS autoscaling | `40` |

### Pod Resource Configuration (EKS)

| Variable | Description | Example |
|----------|-----------|--------|
| `LITELLM_CPU_REQUEST` | CPU request for the LiteLLM container | `1000m` |
| `LITELLM_CPU_LIMIT` | CPU limit for the LiteLLM container | `1500m` |
| `LITELLM_MEMORY_REQUEST` | Memory request for the LiteLLM container | `2Gi` |
| `LITELLM_MEMORY_LIMIT` | Memory limit for the LiteLLM container | `3Gi` |
| `MIDDLEWARE_CPU_REQUEST` | CPU request for the middleware container | `400m` |
| `MIDDLEWARE_CPU_LIMIT` | CPU limit for the middleware container | `500m` |
| `MIDDLEWARE_MEMORY_REQUEST` | Memory request for the middleware container | `1024Mi` |
| `MIDDLEWARE_MEMORY_LIMIT` | Memory limit for the middleware container | `2Gi` |

> **Warning:** The combined CPU and memory requests of both containers must fit the chosen instance type. For the default values (1400m CPU and ~3Gi memory), at least a `t3.large` instance (2 vCPUs, 8 GB) is recommended.

### HPA Configuration (Horizontal Pod Autoscaler)

| Variable | Description | Example |
|----------|-----------|--------|
| `ENABLE_HPA` | Enables the HorizontalPodAutoscaler for the LiteLLM deployment | `true` |
| `HPA_MIN_REPLICAS` | Minimum number of pod replicas | `1` |
| `HPA_MAX_REPLICAS` | Maximum number of pod replicas | `20` |
| `HPA_CPU_TARGET_PERCENTAGE` | Target CPU utilization percentage for scaling | `70` |
| `HPA_MEMORY_TARGET_PERCENTAGE` | Target memory utilization percentage for scaling | `80` |

### Database Configuration (RDS)

| Variable | Description | Example |
|----------|-----------|--------|
| `RDS_INSTANCE_CLASS` | RDS PostgreSQL instance class | `db.t3.small` |
| `RDS_ALLOCATED_STORAGE_GB` | RDS storage size in GB | `20` |
| `RDS_MULTI_AZ` | Enables Multi-AZ deployment for RDS | `false` |

### Redis Configuration (ElastiCache)

| Variable | Description | Example |
|----------|-----------|--------|
| `REDIS_NODE_TYPE` | Redis node type | `cache.t3.micro` |
| `REDIS_NUM_CACHE_CLUSTERS` | Number of Redis clusters (primary + replicas) | `2` |

### Okta Authentication Configuration

| Variable | Description | Example |
|----------|-----------|--------|
| `OKTA_ISSUER` | Okta issuer URL for OAuth 2.0 JWT authentication. Leave empty to disable | `https://dev-xxx.okta.com/oauth2/default` |
| `OKTA_AUDIENCE` | Okta token audience | `api://default` |

### LLM Provider API Keys

Set the API keys for the providers you want to use. Use `placeholder` for unused providers.

| Variable | Provider |
|----------|----------|
| `OPENAI_API_KEY` | OpenAI |
| `AZURE_OPENAI_API_KEY` | Azure OpenAI |
| `AZURE_API_KEY` | Azure |
| `ANTHROPIC_API_KEY` | Anthropic |
| `GROQ_API_KEY` | Groq |
| `COHERE_API_KEY` | Cohere |
| `GEMINI_API_KEY` | Google Gemini |
| `MISTRAL_API_KEY` | Mistral AI |
| `DEEPSEEK_API_KEY` | DeepSeek |
| `NVIDIA_NIM_API_KEY` | NVIDIA NIM |
| `XAI_API_KEY` | xAI (Grok) |
| `PERPLEXITYAI_API_KEY` | Perplexity AI |
| `GITHUB_API_KEY` | GitHub Models |
| `AI21_API_KEY` | AI21 Labs |
| `HF_TOKEN` / `HUGGINGFACE_API_KEY` | HuggingFace |
| `DATABRICKS_API_KEY` | Databricks |
| `CODESTRAL_API_KEY` | Codestral (Mistral) |
| `AZURE_AI_API_KEY` | Azure AI |

### Observability Configuration

| Variable | Description | Example |
|----------|-----------|--------|
| `LANGSMITH_API_KEY` | LangSmith API key for tracing | `` |
| `LANGSMITH_PROJECT` | LangSmith project name | `my-project` |
| `LANGSMITH_DEFAULT_RUN_NAME` | Default name for LangSmith runs | `litellm-run` |
| `LANGFUSE_PUBLIC_KEY` | Langfuse public key | `` |
| `LANGFUSE_SECRET_KEY` | Langfuse secret key | `` |
| `LANGFUSE_HOST` | Langfuse server URL. Default: `https://cloud.langfuse.com` | `` |

### LiteLLM Interface Configuration

| Variable | Description | Example |
|----------|-----------|--------|
| `DISABLE_SWAGGER_PAGE` | Disables the Swagger/OpenAPI page | `false` |
| `DISABLE_ADMIN_UI` | Disables the LiteLLM admin interface | `false` |

### Getting the LiteLLM UI Admin Password

After deployment, the LiteLLM UI admin password is generated automatically and stored in AWS Secrets Manager with the prefix `LiteLLMMasterSalt-`.

To get it with the AWS CLI:

```bash
# List the secret
aws secretsmanager list-secrets --region <your-region> --query 'SecretList[?starts_with(Name, `LiteLLMMasterSalt-`)].Name'

# Get the secret value
aws secretsmanager get-secret-value \
  --region <your-region> \
  --secret-id <secret-name> \
  --query 'SecretString' \
  --output text
```

The response is a JSON object with these fields:
```json
{
  "LITELLM_MASTER_KEY": "sk-xxxxxxxxxxxxxxxxxxxxxxx",
  "LITELLM_SALT_KEY": "sk-xxxxxxxxxxxxxxxxxxxxxxx"
}
```

Use the value of `LITELLM_MASTER_KEY` as the password to access the LiteLLM admin UI with the username `admin`.

### Changing the LiteLLM UI Admin Password

After deployment, you can change the password in two ways:

**Option 1: In the LiteLLM UI**

Open the LiteLLM admin interface, go to **Settings** and change the master key directly in the interface.

**Option 2: In AWS Secrets Manager**

1. Update the secret value in AWS Secrets Manager:
```bash
aws secretsmanager update-secret \
  --region <your-region> \
  --secret-id <secret-name> \
  --secret-string '{"LITELLM_MASTER_KEY": "sk-new-password", "LITELLM_SALT_KEY": "sk-current-salt-value"}'
```

2. Restart the deployment so the pod loads the new value:
```bash
kubectl rollout restart deployment/litellm-deployment
```

> **Warning:** Do not run `deploy.sh` to change the password. Terraform does not change the secret value after creation, because the `random_password` resource already exists in the state. The password would only be regenerated after a full teardown and redeployment.

### Access to Amazon Bedrock Models

The deployment automatically grants IAM permissions to call the Amazon Bedrock API through two policies:

- **EKS node group role**: inline policy with `bedrock:*` on all resources
- **LiteLLM pod IRSA role**: inline policy with `bedrock:*` on all resources

These policies are broad. For production, restrict them to the models and actions you need.

Many Bedrock models are available by default, with no access request. Some third-party models have additional requirements:

- **AWS Marketplace permissions**: the first call to a third-party model starts a subscription, which requires permissions such as `aws-marketplace:Subscribe`. The gateway roles do not include them, so make the first call with an identity that has them, for example in the Amazon Bedrock console playground.
- **Anthropic models**: some models require you to submit use case details once per account or organization.

If these requirements are not met, calls return an `AccessDeniedException` error. See [Request access to models](https://docs.aws.amazon.com/bedrock/latest/userguide/model-access.html) for the current rules.

> **Note:** Make sure the models you want are supported in the region where the solution is deployed.

### Security Considerations

Each deployment scenario has different security characteristics:

1. **Direct ALB access (without CloudFront)**:
   - The ALB is directly accessible from the internet
   - WAF protection is crucial for this deployment
   - Consider IP-based restrictions if possible

2. **CloudFront with a public ALB**:
   - The ALB is in public subnets but protected by custom header authentication
   - Only traffic with the correct CloudFront secret header is allowed (except health check paths)
   - CloudFront provides an additional security layer with AWS Shield Standard DDoS protection
   - Best balance of accessibility and security for public services

3. **Private VPC deployment**:
   - Highest security, with no direct internet exposure
   - Requires VPN or Direct Connect for access
   - Consider it for sensitive workloads or internal services

All scenarios include:
- HTTPS for client connections
- Security groups to control traffic
- WAF protection against common attacks
- Dedicated IAM roles for each component

> **Note:** HTTPS connections require TLS 1.2 or later on both EKS and ECS (`ELBSecurityPolicy-TLS13-1-2-2021-06` policy). On EKS, the ALB redirects HTTP (port 80) to HTTPS. On ECS, port 80 stays open without a redirect because it is used as the CloudFront origin. On both platforms, configure clients with the `https://` URL, because the first request to an `http://` URL is sent unencrypted.
>
> If you deployed on EKS before this change, running `deploy.sh` again does not update the existing Ingress. Apply the new policy and the redirect with:
>
> ```bash
> kubectl annotate ingress litellm-ingress alb.ingress.kubernetes.io/ssl-policy=ELBSecurityPolicy-TLS13-1-2-2021-06 alb.ingress.kubernetes.io/ssl-redirect='443' --overwrite
> ```

### CloudFront Authentication

When CloudFront is used, a custom security mechanism is implemented:

1. CloudFront adds a secret header (`X-CloudFront-Secret`) to all requests sent to the ALB
2. The ALB has listener rules that check this header before allowing access
3. Health check paths are specifically exempt, to allow CloudFront origin health checks
4. The secret is stable across deployments (it does not change unless explicitly changed)

This provides a robust defense against direct ALB access, even if someone discovers your ALB's domain name. The secret is shown only once after creation in the Terraform outputs and is marked as sensitive.

## Cost

### Sample Cost Tables

The following tables show a sample monthly cost breakdown for running this solution on ECS and EKS in the `us-east-1` (N. Virginia) region. The estimates come from the AWS Pricing Calculator and use the sizes listed in each table, which differ from the current defaults in `.env.template` (for example, `t3.xlarge` nodes and a single-AZ `db.t3.small` database). LLM usage is not included. Review the estimate for your own configuration.

**For the ECS container orchestration platform:**

| **AWS service**                          | Dimensions                                                                                       | Cost, month [USD] |
| ---------------------------------------- | ------------------------------------------------------------------------------------------------- | ----------------- |
| Amazon Elastic Container Service (ECS)   | OS: Linux, CPU architecture: ARM, 24 hours, 2 tasks per day, 4 GB memory, 20 GB ephemeral storage | 115.33            |
| Amazon Virtual Private Cloud (VPC)       | 1 VPC, 4 subnets, 1 NAT Gateway, 1 public IPv4, 100 GB outbound data per month                    | 50.00             |
| Amazon Elastic Container Registry (ECR)  | 5 GB image storage/month                                                                          | 0.50              |
| Amazon Elastic Load Balancer (ALB)       | 1 ALB, 1 TB/month                                                                                 | 24.62             |
| Amazon Simple Storage Service (S3)       | 100 GB/month                                                                                      | 7.37              |
| Amazon Relational Database Service (RDS) | 2 db.t3.micro nodes, 100% utilization, multi-AZ, 2 vCPU, 1 GiB memory                             | 98.26             |
| Amazon ElastiCache Service (Redis OSS)   | 2 cache.t3.micro nodes, 2 vCPU, 0.5 GiB memory, up to 5 GB network performance, 100% utilization  | 24.82             |
| Amazon Route 53                          | 1 hosted zone, 1 million standard queries/month                                                   | 26.60             |
| Amazon CloudWatch                        | 25 metrics to retain                                                                              | 12.60             |
| AWS Secrets Manager                      | 5 secrets, 30 days, 1 million API calls per month                                                 | 7.00              |
| AWS Key Management Service (KMS)         | 1 key, 1 million symmetric requests                                                               | 4.00              |
| AWS WAF                                  | 1 web ACL, 2 rules                                                                                | 7.00              |
| AWS Certificate Manager                  | 1 certificate                                                                                     | free              |
| **TOTAL**                                |                                                                                                   | **$378.10/month** |

For a detailed cost estimate of an ECS deployment, create an AWS Pricing Calculator estimate like [this one](https://calculator.aws/#/estimate?id=8bce7fe949694f4ddbb08c9974ddcda9d13b1398).

**For the EKS container orchestration platform:**

| **AWS service**                          | Dimensions                                                                                       | Cost, month [USD] |
| ---------------------------------------- | ------------------------------------------------------------------------------------------------- | ----------------- |
| Amazon Elastic Kubernetes Service (EKS)  | 1 control plane                                                                                   | 73.00             |
| Amazon Elastic Compute Cloud (EC2)       | EKS compute nodes, 2 t4g.medium nodes                                                             | 49.06             |
| Amazon Virtual Private Cloud (VPC)       | 1 VPC, 4 subnets, 1 NAT Gateway, 1 public IPv4, 100 GB outbound data per month                    | 50.00             |
| Amazon Elastic Container Registry (ECR)  | 5 GB image storage/month                                                                          | 0.50              |
| Amazon Elastic Load Balancer (ALB)       | 1 ALB, 1 TB/month                                                                                 | 24.62             |
| Amazon Simple Storage Service (S3)       | 100 GB/month                                                                                      | 7.37              |
| Amazon Relational Database Service (RDS) | 2 db.t3.micro nodes, 100% utilization, multi-AZ, 2 vCPU, 1 GiB memory                             | 98.26             |
| Amazon ElastiCache Service (Redis OSS)   | 2 cache.t3.micro nodes, 2 vCPU, 0.5 GiB memory, up to 5 GB network performance, 100% utilization  | 24.82             |
| Amazon Route 53                          | 1 hosted zone, 1 million standard queries/month                                                   | 26.60             |
| Amazon CloudWatch                        | 25 metrics to retain                                                                              | 12.60             |
| AWS Secrets Manager                      | 5 secrets, 30 days, 1 million API calls per month                                                 | 7.00              |
| AWS Key Management Service (KMS)         | 1 key, 1 million symmetric requests                                                               | 4.00              |
| AWS WAF                                  | 1 web ACL, 2 rules                                                                                | 7.00              |
| AWS Certificate Manager                  | 1 certificate                                                                                     | free              |
| **TOTAL**                                |                                                                                                   | **$384.83/month** |

For a detailed cost estimate of an EKS deployment, create an AWS Pricing Calculator estimate like [this one](https://calculator.aws/#/estimate?id=2e331688341278d6e3e1a8b38c8ba76756e71f08).

## Security

Security responsibilities are shared between you and AWS. This [shared responsibility model](https://aws.amazon.com/compliance/shared-responsibility-model/) reduces your operational burden because AWS operates, manages and controls components including the host operating system, the virtualization layer, and the physical security of the facilities where the services operate. For more information about AWS security, visit [AWS Cloud Security](http://aws.amazon.com/security/).

Key security components and considerations:

### Identity and Access Management (IAM)

- **IAM roles**: The architecture deploys dedicated IAM roles (`litellm-stack-developers`, `litellm-stack-operators`) to manage access to ECS or EKS cluster resources. Review their permissions, and those of the gateway roles, so that users and services have only the access they need.
- **EKS managed node groups**: These groups use a dedicated IAM role (`litellm-stack-eks-nodegroup-role`) with the permissions required for nodes to join the cluster and for pods to access AWS services.

### Network Security

- **Amazon VPC**: ECS or EKS clusters are deployed inside a VPC (newly created, or an existing one set in the deployment configuration) with public and private subnets across multiple Availability Zones, providing network isolation.
- **Security groups**: Security groups are typically used to control inbound and outbound traffic for EC2 instances and other resources in the VPC.
- **NAT Gateways**: Deployed in public subnets to allow outbound internet access for resources in private subnets while preventing inbound access from the internet.

### Data Protection

- **Amazon EBS encryption**: EBS volumes used by EC2 instances for EKS compute nodes are typically encrypted to protect data at rest.
- **AWS Key Management Service (KMS)**: Used to manage encryption keys for various services, including EBS volume encryption.
- **AWS Secrets Manager**: Used to securely store external model provider credentials and other sensitive settings.

### Kubernetes-Specific Security

- **Kubernetes RBAC**: Role-based access control is implemented in the EKS cluster to manage fine-grained access to Kubernetes resources.
- **AWS Certificate Manager**: Integrated to manage SSL/TLS certificates for secure communication.
- **AWS Identity and Access Management**: Used for role-based and policy-based access to AWS services and resources, including ECS or EKS cluster resources.

### Monitoring and Logging

- **Amazon CloudWatch**: Used to monitor and log AWS resources and applications running in the EKS cluster.

### Container Security

- **Amazon ECR**: Stores container images in a secure, encrypted repository. It includes vulnerability scanning to identify security issues in your container images.

### Secrets Management

- **AWS Secrets Manager**: Securely stores external model provider credentials and other sensitive settings.

### Additional Security Considerations

- Regularly update and patch ECS or EKS clusters, compute nodes and container images.
- Implement network policies to control pod-to-pod communication within the cluster.
- Use Pod Security Standards to enforce security best practices for pods.
- Implement proper logging and auditing for AWS and Kubernetes resources.
- Regularly review and rotate IAM and Kubernetes RBAC permissions.

## Notices

Users are responsible for making their own independent assessment of the information in this guidance. This guidance is for informational purposes only.

## References

AWS: [Guidance for Multi-Provider Generative AI Gateway on AWS](https://aws-solutions-library-samples.github.io/ai-ml/guidance-for-multi-provider-generative-ai-gateway-on-aws.html)
