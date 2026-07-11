Our software runs on Amazon's [Fargate](https://aws.amazon.com/fargate/).

# Environments

There are two running systems on AWS: the test environment (AWS account 231168606641) and the production environment (AWS account 968457613372).

## Production
* Production environment domain: tctalent.org

## Test (aka Staging)
* Test environment domain: tctalent-test.org

TC Test uses a sandbox version of the Salesforce production environment. On your personal dev machines, you will also be pointed to this sandbox. For access to sandbox and production Salesforce contact a code maintainer, who will be able to arrange it for you.

# Urls

The Talent Catalog's url is tctalent.org - which stands for Talent Catalog Talent

The url used to be tbbtalent.org but we moved away from that TBB branded url to reflect the open access to the Talent Catalog resource for partners other than just TBB.

However, there are many tbbtalent.org links out there, so we have configured all tbbtalent.org links to automatically redirect to an equivalent tctalent.org link. This redirection is managed by AWS using Cloudfront and an S3 static redirecting website. 

See 
* https://www.fernandomc.com/posts/serverless-domain-forwarding-aws/
* https://docs.aws.amazon.com/AmazonS3/latest/userguide/website-hosting-custom-domain-walkthrough.html 
* https://aws.amazon.com/premiumsupport/knowledge-center/cloudfront-serve-static-website/

The certificate for tbbtalent.org (and *.tbbtalent.org) is installed on Cloudfront.

# Building

Pushing to the master branch of our GitHub repository triggers a build 
on GitHub as defined by the 
[workflow .github/workflows/tbb-prod-build-deploy.yml](https://github.com/talentbeyondboundaries/tbbtalentv2/actions/workflows/tbb-prod-build-deploy.yml). 

Pushing to the staging branch of our GitHub repository triggers a build 
on GitHub as defined by the 
[workflow .github/workflows/tbb-test-build-deploy.yml](https://github.com/talentbeyondboundaries/tbbtalentv2/actions/workflows/tbb-test-build-deploy.yml). 

A successful build will upload a new version to Amazon's AWS Elastic Container 
Registry of the production or test environment. 

# Running

In order to run a new build one more step is required to force 
a redeployment. Select our service (see [[Monitoring#configuration-and-status]]), 
click on "Update" and check "Force deployment".
There is no downtime for users.
The old version is used until the new version is fully deployed.

# Rebooting a Redis Node in AWS ElastiCache

How to reboot a Redis node in AWS ElastiCache? The same process can be used for any environment (for example, **staging** or **production**).

> **Note:** Rebooting a Redis node may briefly interrupt connectivity. Perform this action only when necessary and notify the team if required.

### Reboot Procedure

1. Sign in to the **AWS Management Console**.
2. Navigate to **ElastiCache**.
3. Select the appropriate **AWS Region**.
4. In the left navigation menu, select **Redis OSS**.
5. Open the Redis cluster you want to manage.
6. Under **Node/Shards**, select the Redis node you want to reboot.
7. Verify that you have selected the correct node.
8. Click **Actions**.
9. Select **Reboot node**.
10. Confirm the reboot.

### Example

### Production

| Setting | Value |
|---------|-------|
| Cluster | `tc-prod-cache` |
| Node | `tc-prod-cache-003` |
| Role | `Primary` |

# Configuration

In general we use default configuration values. This section documents changes we have made to the default configuration.

## Scaling

Fargate can run multiple instances of your software, scaling up and down the number of instances according to demand. We have configured our scaling to be based on CPU usage. This is known as the "scaling policy" of our service.

To set the scaling policy, select our service (see [[Monitoring#configuration-and-status]]), then click on Update. Click on "Next Step" until you see "Set Auto Scaling". Select "Service Auto Scaling" to "Configure Service Auto Scaling to adjust your service’s desired count".
We have configured minimum of 2 tasks (instances) and a maximum of 4, with an initial desired number of 2. We have added a scaling policy called "CPU Usage" which sets "ECS service metric" to "ECSServiceAverageCPUUtilization" with a target value of 60 (percent of CPU). 


## CPU and Memory

Our instances (Spring Boot applications) require a certain amount of memory to run correctly, but can run on a modest amount of CPU. Accordingly we have configured each instance to use the minimum CPU made available by Fargate.

So from [Fargate's supported configurations](https://aws.amazon.com/fargate/pricing/), we have selected 0.25vCPU and 2Gb of memory.
This is configured in the task definition of our tasks - "tbb-task-definition". Click on the Task Definition shown for our service (see [[Monitoring#configuration-and-status]]). 
Note that 0.25vCPU (ie a quarter of a standard CPU) is expressed as 256 CPU units in the task definitions.

## Health check delay

Our application takes some time starting up. We don't want to start health checks until our software has completed start up. There is a Fargate service configuration parameter called "Health check grace period" which is the number of seconds to wait after starting an instance before starting health checks. It defaults to zero. We have set it to 300 seconds.

To set it, select our service (see [[Monitoring#configuration-and-status]]), then click on Update. Click on "Next Step" until you see "Health check grace period", then set it to the above value.


## Health check configuration

Health checks are carried out by the load balancer on its "target group". The target group represents the balanced instances. 

To change health check configuration, go to the load balancer target group (see [[Monitoring#health]]), select the Group Details tab and click Edit. We changed the following "Advanced Health Check Settings".

### Timeout and Interval
Timeout default is 5 seconds. We changed this to 60 seconds - allowing for some time consuming operations, notably uploads or reporting.
Interval must be greater than Timeout, so we changed it to 70 seconds.

### Success Codes
The default was that only HTTP code 200 was treated as a success code. We also use code 302, so added that as well.

See [this list of HTTP status codes](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes).
