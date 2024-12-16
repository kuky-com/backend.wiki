# Kuky Backend Infrastructure

The Kuky backend server is hosted on AWS (Account: `608961235058`) in the `ap-southeast-2` region, utilizing ECS with Fargate for container orchestration.

### API Endpoints
- **Staging API Endpoint:** [https://dev.api.kuky.com](https://dev.api.kuky.com)
- **Production API Endpoint:** [https://dev.api.kuky.com](https://dev.api.kuky.com)

### ECS Clusters
Each environment (staging and production) is managed in a separate ECS cluster:
- **Staging Cluster:** [KukyStaging](https://ap-southeast-2.console.aws.amazon.com/ecs/v2/clusters/KukyStaging/services?region=ap-southeast-2)
- **Production Cluster:** [KukyProduction](https://ap-southeast-2.console.aws.amazon.com/ecs/v2/clusters/KukyProduction?region=ap-southeast-2)

### Container Registry
The backend application is built into a Docker container and pushed to AWS Elastic Container Registry (ECR). While local pushes are possible, they are not recommended.
- **Staging Container Registry:** [public.ecr.aws/i9x4g8p2/kuky/staging-backend](https://ap-southeast-2.console.aws.amazon.com/ecr/repositories/public/608961235058/kuky/staging-backend?region=ap-southeast-2)
- **Production Container Registry:** [public.ecr.aws/i9x4g8p2/kuky/production-backend](https://ap-southeast-2.console.aws.amazon.com/ecr/repositories/public/608961235058/kuky/production-backend?region=ap-southeast-2)

### Task Definitions
Each service has a corresponding task definition where environment variables, container mappings, and registry details are configured:
- **Staging Task Definition:** [kuky-staging-backend](https://ap-southeast-2.console.aws.amazon.com/ecs/v2/task-definitions/kuky-staging-backend?status=ACTIVE&region=ap-southeast-2)
- **Production Task Definition:** [kuky-production-backend](https://ap-southeast-2.console.aws.amazon.com/ecs/v2/task-definitions/kuky-production-backend?status=ACTIVE&region=ap-southeast-2)

### Environment Variables
Environment variables are stored and managed in **AWS Secrets Manager** as key-value pairs. When adding a new secret, ensure it is referenced in the task definition for the respective environment.

- **Staging Secrets:** [kuky-staging-backend](https://ap-southeast-2.console.aws.amazon.com/secretsmanager/secret?name=kuky-staging-backend&region=ap-southeast-2)
- **Production Secrets:** [kuky-production-backend](https://ap-southeast-2.console.aws.amazon.com/secretsmanager/secret?name=kuky-staging-backend&region=ap-southeast-2)

Refer to [Amazon ECS Secrets Documentation](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/secrets-envvar-secrets-manager.html#secrets-envvar-secrets-manager-update-container-definition) for instructions on referencing specific keys within a secret.

### Logging
Logs are available in **CloudWatch** and can also be accessed through the ECS Service Logs tab.

- **Staging Logs:** [CloudWatch Logs - Staging](https://ap-southeast-2.console.aws.amazon.com/cloudwatch/home?region=ap-southeast-2#logsV2:log-groups/log-group/$252Fecs$252Fkuky-staging-backend/log-events)
- **Production Logs:** [CloudWatch Logs - Production](https://ap-southeast-2.console.aws.amazon.com/cloudwatch/home?region=ap-southeast-2#logsV2:log-groups/log-group/$252Fecs$252Fkuky-production-backend/log-events)

### Services
ECS services manage the scaling of backend containers. Currently, each service is configured to maintain one running task, with the ability to scale based on traffic in the future. To deploy the latest version of the backend, update the service with the latest task definition revision.

### Load Balancer
An **Application Load Balancer** (ALB) is used to route traffic to the backend containers, which have dynamic IPs. The ALB also performs health checks on the `/health` API endpoint.

- **Staging Load Balancer:** [kuky-backend-staging-856574422.ap-southeast-2.elb.amazonaws.com](https://ap-southeast-2.console.aws.amazon.com/ec2/home?region=ap-southeast-2#LoadBalancer:loadBalancerArn=arn:aws:elasticloadbalancing:ap-southeast-2:608961235058:loadbalancer/app/kuky-backend-staging/1f907feed140da8a;tab=listeners)
- **Production Load Balancer:** [kuky-backend-production-679826836.ap-southeast-2.elb.amazonaws.com](https://ap-southeast-2.console.aws.amazon.com/ec2/home?region=ap-southeast-2#LoadBalancer:loadBalancerArn=arn:aws:elasticloadbalancing:ap-southeast-2:608961235058:loadbalancer/app/kuky-backend-production/9c535be24843300b;tab=listeners)


## CI/CD


### Environment Variables and Secrets Management

Environment variables and secrets are configured and managed within the **Settings > Actions** section for each environment.

### Authentication

Authentication is handled using an AWS OIDC (OpenID Connect) provider linked to our GitHub account, ensuring secure access to AWS resources.

### Branch Deployment Strategy

- The `master` branch is configured to deploy to the **KukyProduction** environment.
- The `dev` branch is configured to deploy to the **KukyStaging** environment.

### Deployments

Can be seen [here](https://github.com/kuky-com/backend/actions/workflows/aws.yaml).