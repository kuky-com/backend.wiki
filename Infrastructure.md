# Kuky backend infrastructure
 The backend server is hosted on AWS, account number `608961235058`, region `ap-southeast-2` in a ECS cluster. The service runs on Fargate.
 - Staging API endpoint [https://dev.api.kuky.com](https://dev.api.kuky.com)
 - Production API endpoint [https://dev.api.kuky.com]](https://dev.api.kuky.com)
## Clusters
Each environment (staging/prod) has its own separate ECS cluster  
 - Staging cluster: [KukyStaging](https://ap-southeast-2.console.aws.amazon.com/ecs/v2/clusters/KukyStaging/services?region=ap-southeast-2)
 - Production Cluster [KukyProduction](https://ap-southeast-2.console.aws.amazon.com/ecs/v2/clusters/KukyProduction?region=ap-southeast-2)

## Container registry 
The backend code is build into a docker container and pushed into AWS container registry. You can also push from the local machine, but it's not recommanded. 
- Staging Container registry: [public.ecr.aws/i9x4g8p2/kuky/staging-backend](https://ap-southeast-2.console.aws.amazon.com/ecr/repositories/public/608961235058/kuky/staging-backend?region=ap-southeast-2)
- Production Container registry [public.ecr.aws/i9x4g8p2/kuky/production-backend](https://ap-southeast-2.console.aws.amazon.com/ecr/repositories/public/608961235058/kuky/production-backend?region=ap-southeast-2)

## Task definition 
For each service there's a task definition. The environment variables are defined in here, also the container mapping and registry location. 


- Staging backend task definition [kuky-staging-backend](https://ap-southeast-2.console.aws.amazon.com/ecs/v2/task-definitions/kuky-staging-backend?status=ACTIVE&region=ap-southeast-2)
- Production backend task definition [kuky-production-backend](https://ap-southeast-2.console.aws.amazon.com/ecs/v2/task-definitions/kuky-production-backend?status=ACTIVE&region=ap-southeast-2)

## Environment variables
Environment variables are defined in Amazon Secret Manager (sts) as key/value pairs
 - Staging secrets: [kuky-staging-backend](https://ap-southeast-2.console.aws.amazon.com/secretsmanager/secret?name=kuky-staging-backend&region=ap-southeast-2)
 - Production secrets [kuky-production-backend](https://ap-southeast-2.console.aws.amazon.com/secretsmanager/secret?name=kuky-staging-backend&region=ap-southeast-2)
Specific secrets can be edited in the file. To add a new secret, you must also add it in the specific environment task and reference it as a key. See `Example referencing a specific key within a secret` from [here](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/secrets-envvar-secrets-manager.html#secrets-envvar-secrets-manager-update-container-definition)

## Logs 

Logs are stored in CloudWatch, but you can also see them in `Clusters > select your cluster > Services > select your service > Logs tab` 
- Staging CloudWatch logs: [here](https://ap-southeast-2.console.aws.amazon.com/cloudwatch/home?region=ap-southeast-2#logsV2:log-groups/log-group/$252Fecs$252Fkuky-staging-backend/log-events)
- Production CloudWatch logs: [here](https://ap-southeast-2.console.aws.amazon.com/cloudwatch/home?region=ap-southeast-2#logsV2:log-groups/log-group/$252Fecs$252Fkuky-production-backend/log-events)

## Services 
Services are responsible with scaling the backend in one or multiple containers. At the moment, we have only 1 desired task, but in the future we can scale automatically based on traffic. To get the latest version of a task running you need to update the service with the latest task revision.

## Load balancer 
We are using an Application Load Balancer. It redirects the traffic from the web to our containers that change ips everytime they are restarted. The load balancer also does health checks on `/health` API endpoint. The api endpoints point here. 

- Staging load balancer [kuky-backend-staging-856574422.ap-southeast-2.elb.amazonaws.com](https://ap-southeast-2.console.aws.amazon.com/ec2/home?region=ap-southeast-2#LoadBalancer:loadBalancerArn=arn:aws:elasticloadbalancing:ap-southeast-2:608961235058:loadbalancer/app/kuky-backend-staging/1f907feed140da8a;tab=listeners)
- Production load balancer [kuky-backend-production-679826836.ap-southeast-2.elb.amazonaws.com](https://ap-southeast-2.console.aws.amazon.com/ec2/home?region=ap-southeast-2#LoadBalancer:loadBalancerArn=arn:aws:elasticloadbalancing:ap-southeast-2:608961235058:loadbalancer/app/kuky-backend-production/9c535be24843300b;tab=listeners)


