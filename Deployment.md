Our software runs on Amazon's [Fargate](https://aws.amazon.com/fargate/).

# Configuration

In general we use default configuration values. This section documents changes we have made to the default configuration.

## Health checking

Health checks are carried out by the load balancer on its "target group". The target group represents the balanced instances. 

To change health check configuration, go to the load balancer target group (see [[Monitoring#health]]), select the Group Details tab and click Edit.

