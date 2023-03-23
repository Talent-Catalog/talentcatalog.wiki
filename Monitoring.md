# Configuration and Status

[Production ECS Console](https://us-east-1.console.aws.amazon.com/ecs/v2/clusters/new-tbb-cluster/services/tbb-service-with-lb/health?region=us-east-1)

[Test ECS Console](https://us-east-1.console.aws.amazon.com/ecs/v2/clusters/tctalent-test/services/tctalent-test/health?region=us-east-1)

# Metrics

[Cloudwatch ECS Dashboard](https://console.aws.amazon.com/cloudwatch/home?region=us-east-1#cw:dashboard=ECS)

# Health
[Load balancer target group](https://us-east-1.console.aws.amazon.com/ec2/v2/home?region=us-east-1#TargetGroup:targetGroupArn=arn:aws:elasticloadbalancing:us-east-1:968457613372:targetgroup/tg-any-ip-HTTP8080/746acabdf1671c5f) (then click on Monitoring tab). See [this post](https://aws.amazon.com/premiumsupport/knowledge-center/ecs-fargate-health-check-failures/) for troubleshooting health check failures.

# Logs

[Cloudwatch Log groups](https://console.aws.amazon.com/cloudwatch/home?region=us-east-1#logsV2:log-groups/log-group/$252Fecs$252Ftbb-task-definition)
