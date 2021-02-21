Our software runs on Amazon's [Fargate](https://aws.amazon.com/fargate/).

# Configuration

In general we use default configuration values. This section documents changes we have made to the default configuration.

## Health checking

Health checks are carried out by the load balancer on its "target group". The target group represents the balanced instances. 
You can see our target group by viewing our service and selecting the Details Tab. Click on the target group name to see details of that group

[john was here](#anchor-john)