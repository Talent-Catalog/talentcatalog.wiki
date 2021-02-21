Our software runs on Amazon's [Fargate](https://aws.amazon.com/fargate/).

# Configuration

In general we use default configuration values. This section documents changes we have made to the default configuration.

## Health checking

Health checks are carried out by the load balancer on its "target group". The target group represents the balanced instances. 

To change health check configuration, go to the load balancer target group (see [[Monitoring#health]]), select the Group Details tab and click Edit. We changed the following "Advanced Health Check Settings".

### Timeout and Interval
Timeout default is 5 seconds. We changed this to 60 seconds - allowing for some time consuming operations, notably uploads or reporting.
Interval must be greater than Timeout, so we changed it to 70 seconds.

### Success Codes
The default was that only HTTP code 200 was treated as a success code. We also use code 302, so added that as well.

See [this list of HTTP status codes](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes).

