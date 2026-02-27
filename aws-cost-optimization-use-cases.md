
A comprehensive guide for business teams and developers using AWS Cost Optimization Power with Kiro CLI. Each use case represents practical scenarios you'll encounter in production environments.

---

## Table of Contents
1. [Monthly Cost Analysis & Reporting (Use Cases 1-8)](#monthly-cost-analysis--reporting)
2. [Service-Specific Optimization (Use Cases 9-16)](#service-specific-optimization)
3. [Right-Sizing & Resource Optimization (Use Cases 17-24)](#right-sizing--resource-optimization)
4. [Reserved Instances & Savings Plans (Use Cases 25-30)](#reserved-instances--savings-plans)
5. [Cost Anomaly Detection (Use Cases 31-36)](#cost-anomaly-detection)
6. [Multi-Account & Team Cost Management (Use Cases 37-42)](#multi-account--team-cost-management)
7. [Forecasting & Budget Planning (Use Cases 43-47)](#forecasting--budget-planning)
8. [Developer Cost-Aware Applications (Use Cases 48-50)](#developer-cost-aware-applications)

---

## Monthly Cost Analysis & Reporting

### Use Case 1: Executive Monthly Cost Summary
**Business Context:** CFO needs a high-level overview of AWS spending for board presentation

**Prompt:**
```
Show me total AWS costs for the last 3 months broken down by service, and compare month-over-month growth percentage
```

**What it solves:** Provides executive-level visibility into cloud spending trends

**Expected insights:**
- Total spend per month
- Top 5 most expensive services
- Month-over-month percentage changes
- Identification of fastest-growing cost areas

**Action items:**
- Present spending trends to leadership
- Identify services requiring deeper investigation
- Set budget expectations for next quarter

**Business impact:** Enables data-driven budget discussions and strategic planning

---

### Use Case 2: Department Cost Allocation
**Business Context:** Finance team needs to allocate AWS costs to different business units for chargeback

**Prompt:**
```
Break down last month's AWS costs by the "Department" tag (Engineering, Marketing, Sales, Operations) and show cost per department with service breakdown
```

**What it solves:** Accurate cost allocation for internal chargeback/showback

**Expected insights:**
- Cost per department
- Which services each department uses most
- Departments with unexpected high costs
- Untagged resources costing money

**Action items:**
- Send cost reports to department heads
- Implement tagging policies for untagged resources
- Set up department-specific budgets

**Business impact:** Accountability and cost awareness across organization, potential 15-30% cost reduction through visibility

---

### Use Case 3: Project Cost Tracking
**Business Context:** Product manager needs to track costs for a specific product launch

**Prompt:**
```
Show me all costs for resources tagged with Project=MobileAppV2 for the last 60 days, grouped by service and environment (dev, staging, prod)
```

**What it solves:** Project-specific cost tracking and ROI analysis

**Expected insights:**
- Total project spend to date
- Cost distribution across environments
- Most expensive components of the project
- Non-production vs production cost ratio

**Action items:**
- Compare actual costs vs project budget
- Identify if dev/staging environments are oversized
- Optimize before scaling to production

**Business impact:** Prevents budget overruns, enables accurate project ROI calculations

---

### Use Case 4: Cost Spike Investigation
**Business Context:** AWS bill increased by 40% last month unexpectedly

**Prompt:**
```
Compare last month's costs to the previous month by service and usage type. Identify which services had the largest absolute and percentage increases. Show daily cost trends to pinpoint when the spike occurred
```

**What it solves:** Rapid identification of cost anomalies and their root causes

**Expected insights:**
- Exact date when costs increased
- Specific services driving the spike
- Usage patterns that changed
- Whether spike is one-time or ongoing

**Action items:**
- Investigate root cause (new deployment, traffic surge, misconfiguration)
- Implement cost controls to prevent recurrence
- Adjust budgets if spike is justified

**Business impact:** Prevents runaway costs, typical savings of $10K-$100K+ per incident

---

### Use Case 5: Year-over-Year Cost Comparison
**Business Context:** Annual planning requires understanding cost growth trends

**Prompt:**
```
Compare AWS costs for Q4 2025 vs Q4 2024 by service category. Show total growth, cost per customer (if applicable), and cost as percentage of revenue
```

**What it solves:** Strategic cost planning and efficiency metrics

**Expected insights:**
- Annual cost growth rate
- Cost efficiency improvements or degradation
- Services with unsustainable growth
- Unit economics trends

**Action items:**
- Set realistic budget targets for next year
- Identify optimization priorities
- Justify infrastructure investments

**Business impact:** Data-driven annual budgeting, alignment with business growth

---

### Use Case 6: Untagged Resource Cost Analysis
**Business Context:** 30% of AWS costs are untagged, making cost allocation impossible

**Prompt:**
```
Show me all costs for untagged resources in the last month. Break down by service and region. Identify the most expensive untagged resources
```

**What it solves:** Visibility into untagged resource costs for governance

**Expected insights:**
- Total cost of untagged resources
- Services with most untagged resources
- Cost allocation gaps
- Tagging compliance rate

**Action items:**
- Tag high-cost resources immediately
- Implement automated tagging policies
- Set up tag compliance monitoring

**Business impact:** Enables accurate chargeback, improves cost accountability by 20-30%

---

### Use Case 7: Weekend and Off-Hours Cost Analysis
**Business Context:** Suspicion that non-production resources run unnecessarily outside business hours

**Prompt:**
```
Compare AWS costs during business hours (Mon-Fri 8am-6pm) vs off-hours (nights and weekends) for the last month. Break down by environment tag (dev, staging, prod)
```

**What it solves:** Identifies waste from resources running when not needed

**Expected insights:**
- Off-hours cost percentage
- Non-production environments running 24/7
- Potential savings from scheduling

**Action items:**
- Implement auto-shutdown for dev/staging
- Schedule start/stop for non-critical resources
- Educate teams on cost-conscious practices

**Business impact:** 40-60% cost reduction on non-production environments

---

### Use Case 8: Multi-Region Cost Distribution
**Business Context:** Operating in multiple regions, need to understand regional cost efficiency

**Prompt:**
```
Show AWS costs by region for the last quarter. Include cost per region, services used, and data transfer costs between regions. Compare cost efficiency across regions
```

**What it solves:** Regional cost optimization and architecture decisions

**Expected insights:**
- Most expensive regions
- Regional cost differences for same services
- Cross-region data transfer costs
- Opportunities for regional consolidation

**Action items:**
- Consolidate workloads in cost-effective regions
- Optimize cross-region data transfer
- Align region strategy with business needs

**Business impact:** 15-25% savings through regional optimization

---

## Service-Specific Optimization

### Use Case 9: EC2 Instance Right-Sizing Opportunities
**Business Context:** EC2 is 40% of AWS bill, suspect over-provisioning

**Prompt:**
```
Analyze EC2 costs for the last 30 days. Show instances with average CPU utilization below 20% or memory utilization below 30%. Provide right-sizing recommendations with potential savings
```

**What it solves:** Identifies over-provisioned EC2 instances

**Expected insights:**
- Under-utilized instances by type and size
- Recommended instance types
- Potential monthly savings per instance
- Total optimization opportunity

**Action items:**
- Right-size instances during maintenance windows
- Implement auto-scaling where appropriate
- Consider Graviton instances for additional savings

**Business impact:** 30-50% reduction in EC2 costs, typical savings $50K-$500K annually

---

### Use Case 10: RDS Database Cost Optimization
**Business Context:** RDS costs growing faster than application usage

**Prompt:**
```
Show RDS costs by instance type and database engine for the last 90 days. Include storage costs, backup costs, and data transfer. Identify databases with low connection counts or CPU utilization below 30%
```

**What it solves:** RDS over-provisioning and inefficient configurations

**Expected insights:**
- Under-utilized database instances
- Expensive instance types that could be downsized
- Backup storage costs vs retention needs
- Multi-AZ costs vs availability requirements

**Action items:**
- Right-size database instances
- Optimize backup retention policies
- Consider Aurora Serverless for variable workloads
- Evaluate single-AZ for non-critical databases

**Business impact:** 25-40% RDS cost reduction, typical savings $20K-$200K annually

---

### Use Case 11: S3 Storage Class Optimization
**Business Context:** S3 storage costs increasing, most data rarely accessed

**Prompt:**
```
Analyze S3 costs by storage class for the last 6 months. Show total storage per bucket, access patterns, and potential savings from moving to Intelligent-Tiering, Glacier, or Deep Archive
```

**What it solves:** Optimizes S3 storage costs based on access patterns

**Expected insights:**
- Data in Standard storage rarely accessed
- Lifecycle policy opportunities
- Potential savings per bucket
- Objects eligible for cheaper storage classes

**Action items:**
- Implement S3 Intelligent-Tiering
- Create lifecycle policies for infrequent access
- Archive old data to Glacier
- Delete unnecessary data

**Business impact:** 50-70% S3 storage cost reduction, typical savings $10K-$100K annually

---

### Use Case 12: Lambda Function Cost Analysis
**Business Context:** Lambda costs unexpectedly high for serverless architecture

**Prompt:**
```
Show Lambda costs by function for the last month. Include invocation count, average duration, memory configuration, and cost per million invocations. Identify functions with high costs or inefficient configurations
```

**What it solves:** Lambda cost optimization through configuration tuning

**Expected insights:**
- Most expensive Lambda functions
- Over-provisioned memory allocations
- Functions with excessive invocations
- Opportunities for reserved concurrency

**Action items:**
- Optimize function memory allocation
- Reduce cold starts with provisioned concurrency
- Refactor high-invocation functions
- Implement caching to reduce invocations

**Business impact:** 20-40% Lambda cost reduction through optimization

---

### Use Case 13: Data Transfer Cost Deep Dive
**Business Context:** Data transfer costs are 15% of bill, need to understand why

**Prompt:**
```
Analyze data transfer costs for the last month by service, region, and transfer type (inter-region, internet, inter-AZ). Identify top sources of data transfer costs
```

**What it solves:** Reduces expensive data transfer charges

**Expected insights:**
- Most expensive data transfer paths
- Cross-region transfer costs
- Internet egress costs
- Inter-AZ transfer that could be optimized

**Action items:**
- Consolidate resources in same AZ where possible
- Use VPC endpoints to avoid internet charges
- Implement CloudFront for content delivery
- Optimize cross-region replication

**Business impact:** 30-50% data transfer cost reduction, typical savings $15K-$150K annually

---

### Use Case 14: EBS Volume Optimization
**Business Context:** EBS costs high with many unattached or over-provisioned volumes

**Prompt:**
```
Show EBS costs by volume type (gp3, gp2, io2, io1) for the last month. Identify unattached volumes, volumes with low IOPS utilization, and opportunities to migrate from gp2 to gp3
```

**What it solves:** EBS waste and inefficient volume types

**Expected insights:**
- Cost of unattached volumes
- Over-provisioned IOPS
- gp2 volumes that should be gp3
- Snapshot storage costs

**Action items:**
- Delete unattached volumes
- Migrate gp2 to gp3 (20% cheaper)
- Right-size provisioned IOPS
- Implement snapshot lifecycle policies

**Business impact:** 30-40% EBS cost reduction, typical savings $10K-$80K annually

---

### Use Case 15: NAT Gateway Cost Optimization
**Business Context:** NAT Gateway costs surprisingly high for private subnet internet access

**Prompt:**
```
Analyze NAT Gateway costs and data processing charges for the last month. Show data processed per NAT Gateway and identify high-traffic sources
```

**What it solves:** Reduces expensive NAT Gateway data processing charges

**Expected insights:**
- NAT Gateway data processing costs
- Services generating most traffic
- Opportunities for VPC endpoints
- Multi-AZ NAT Gateway redundancy costs

**Action items:**
- Implement VPC endpoints for AWS services
- Consolidate NAT Gateways where appropriate
- Route internal traffic through PrivateLink
- Consider NAT instances for dev environments

**Business impact:** 40-60% NAT Gateway cost reduction, typical savings $5K-$50K annually

---

### Use Case 16: CloudWatch Logs Cost Management
**Business Context:** CloudWatch Logs costs growing exponentially with application scale

**Prompt:**
```
Show CloudWatch Logs costs by log group for the last month. Include ingestion costs, storage costs, and data scanned. Identify log groups with excessive retention or high ingestion rates
```

**What it solves:** Controls CloudWatch Logs costs through retention and filtering

**Expected insights:**
- Most expensive log groups
- Logs with unnecessary retention
- High-volume debug logs in production
- Opportunities for log filtering

**Action items:**
- Reduce retention for non-critical logs
- Implement log filtering at source
- Archive old logs to S3
- Optimize log verbosity in production

**Business impact:** 50-70% CloudWatch Logs cost reduction, typical savings $5K-$40K annually

---

## Right-Sizing & Resource Optimization

### Use Case 17: Idle Resource Identification
**Business Context:** Paying for resources that are provisioned but not actively used

**Prompt:**
```
Identify idle resources across all services: EC2 instances with <5% CPU for 7+ days, RDS instances with zero connections, Load Balancers with no traffic, and Elastic IPs not attached to instances
```

**What it solves:** Eliminates waste from forgotten or unused resources

**Expected insights:**
- Total cost of idle resources
- Resources safe to terminate
- Zombie resources from old projects
- Potential immediate savings

**Action items:**
- Terminate confirmed idle resources
- Implement auto-shutdown policies
- Regular idle resource audits
- Tag resources with expiration dates

**Business impact:** 10-20% immediate cost reduction, typical savings $20K-$200K annually

---

### Use Case 18: Load Balancer Consolidation
**Business Context:** Running many Application Load Balancers, each costing $16-25/month

**Prompt:**
```
Show all Load Balancer costs (ALB, NLB, CLB) for the last month. Identify Load Balancers with low request counts or single target groups that could be consolidated
```

**What it solves:** Reduces Load Balancer proliferation costs

**Expected insights:**
- Number and cost of Load Balancers
- Under-utilized Load Balancers
- Consolidation opportunities
- Classic Load Balancers to migrate

**Action items:**
- Consolidate multiple ALBs using host-based routing
- Migrate CLBs to ALBs for cost savings
- Use path-based routing to reduce ALB count
- Terminate unused Load Balancers

**Business impact:** 30-50% Load Balancer cost reduction, typical savings $5K-$30K annually

---

### Use Case 19: Elastic IP Cost Optimization
**Business Context:** Paying for unattached Elastic IPs ($3.60/month each)

**Prompt:**
```
List all Elastic IP addresses and their costs. Identify unattached EIPs and EIPs attached to stopped instances
```

**What it solves:** Eliminates charges for unused Elastic IPs

**Expected insights:**
- Number of unattached EIPs
- Monthly waste from unused IPs
- EIPs that can be released
- Opportunities to use ALB/NLB instead

**Action items:**
- Release unattached Elastic IPs
- Use Load Balancers instead of EIPs where possible
- Implement EIP monitoring alerts
- Document EIP usage and ownership

**Business impact:** Small but immediate savings, $500-$5K annually

---

### Use Case 20: ECS/EKS Right-Sizing
**Business Context:** Container workloads over-provisioned with excessive CPU/memory

**Prompt:**
```
Analyze ECS task and EKS pod resource utilization for the last 30 days. Show configured vs actual CPU and memory usage. Identify tasks/pods with <30% resource utilization
```

**What it solves:** Right-sizes container resource allocations

**Expected insights:**
- Over-provisioned containers
- Optimal CPU/memory configurations
- Cluster capacity waste
- Potential savings per service

**Action items:**
- Adjust task/pod resource requests and limits
- Implement Vertical Pod Autoscaler (VPA)
- Use Fargate Spot for fault-tolerant workloads
- Optimize cluster node sizes

**Business impact:** 25-40% container infrastructure cost reduction

---

### Use Case 21: Snapshot and AMI Cleanup
**Business Context:** Accumulating old snapshots and AMIs costing thousands monthly

**Prompt:**
```
Show EBS snapshot and AMI costs for the last month. Identify snapshots older than 90 days, orphaned snapshots (volume deleted), and unused AMIs
```

**What it solves:** Reduces storage costs from old backups

**Expected insights:**
- Total snapshot storage costs
- Old snapshots safe to delete
- Orphaned snapshots
- AMIs no longer in use

**Action items:**
- Implement automated snapshot lifecycle policies
- Delete snapshots older than retention requirement
- Remove unused AMIs and associated snapshots
- Tag snapshots with expiration dates

**Business impact:** 40-60% snapshot cost reduction, typical savings $5K-$40K annually

---

### Use Case 22: CloudFront Distribution Optimization
**Business Context:** CloudFront costs high, need to optimize caching and pricing class

**Prompt:**
```
Analyze CloudFront costs by distribution for the last month. Show data transfer costs, request costs, and cache hit rates. Identify distributions with low cache hit rates or using expensive pricing classes
```

**What it solves:** Optimizes CDN costs through better caching and pricing

**Expected insights:**
- Distributions with poor cache performance
- Expensive pricing classes (All Edge Locations)
- Origin fetch costs
- Opportunities for cost optimization

**Action items:**
- Improve cache hit rates through better TTLs
- Use Price Class 100 or 200 instead of All
- Implement origin shield for popular content
- Optimize cache key parameters

**Business impact:** 30-50% CloudFront cost reduction, typical savings $10K-$80K annually

---

### Use Case 23: Redshift Cluster Optimization
**Business Context:** Redshift data warehouse costs high with inconsistent usage

**Prompt:**
```
Show Redshift cluster costs for the last 90 days. Analyze query patterns, cluster utilization, and idle time. Identify opportunities for pause/resume or migration to Redshift Serverless
```

**What it solves:** Optimizes data warehouse costs based on usage patterns

**Expected insights:**
- Cluster utilization patterns
- Idle time percentages
- Query performance vs cluster size
- Serverless vs provisioned cost comparison

**Action items:**
- Implement pause/resume for dev clusters
- Consider Redshift Serverless for variable workloads
- Right-size cluster node types
- Use Reserved Instances for steady workloads

**Business impact:** 40-60% Redshift cost reduction, typical savings $20K-$150K annually

---

### Use Case 24: ElastiCache Right-Sizing
**Business Context:** ElastiCache costs high, unsure if cache size is optimal

**Prompt:**
```
Analyze ElastiCache costs by cluster for the last month. Show memory utilization, eviction rates, and cache hit rates. Identify over-provisioned or under-utilized clusters
```

**What it solves:** Right-sizes cache infrastructure

**Expected insights:**
- Cache memory utilization
- Clusters with low hit rates
- Over-provisioned cache capacity
- Optimal node types and sizes

**Action items:**
- Right-size cache clusters based on utilization
- Optimize cache eviction policies
- Consider Graviton-based nodes
- Implement cache warming strategies

**Business impact:** 25-35% ElastiCache cost reduction, typical savings $5K-$40K annually

---

## Reserved Instances & Savings Plans

### Use Case 25: Reserved Instance Coverage Analysis
**Business Context:** Running significant on-demand EC2, missing RI savings

**Prompt:**
```
Show EC2 on-demand costs for the last 3 months. Identify steady-state workloads running 24/7 that should be covered by Reserved Instances. Calculate potential savings from RI purchases
```

**What it solves:** Maximizes savings through Reserved Instance coverage

**Expected insights:**
- On-demand spend eligible for RIs
- Optimal RI purchase recommendations
- Potential savings (up to 72%)
- Payback period for RI investment

**Action items:**
- Purchase 1-year or 3-year RIs for steady workloads
- Start with Convertible RIs for flexibility
- Monitor RI utilization monthly
- Sell unused RIs on marketplace

**Business impact:** 40-72% savings on covered instances, typical savings $50K-$500K annually

---

### Use Case 26: Savings Plans Recommendation
**Business Context:** Want flexible commitment-based savings across compute services

**Prompt:**
```
Analyze compute costs (EC2, Lambda, Fargate) for the last 6 months. Recommend Compute Savings Plans commitment amount and term (1-year vs 3-year) with projected savings
```

**What it solves:** Flexible savings across multiple compute services

**Expected insights:**
- Optimal Savings Plans commitment
- Projected savings vs on-demand
- Coverage across EC2, Lambda, Fargate
- ROI comparison: 1-year vs 3-year

**Action items:**
- Purchase Compute Savings Plans for flexibility
- Start with 1-year commitment
- Monitor utilization and adjust
- Combine with RIs for maximum savings

**Business impact:** 50-66% savings on compute, typical savings $40K-$400K annually

---

### Use Case 27: Reserved Instance Utilization Monitoring
**Business Context:** Purchased RIs but unsure if they're being fully utilized

**Prompt:**
```
Show Reserved Instance utilization for the last month. Identify RIs with <80% utilization, unused RIs, and opportunities to modify or sell RIs
```

**What it solves:** Ensures RI investments are fully utilized

**Expected insights:**
- RI utilization percentage by instance type
- Unused or under-utilized RIs
- Opportunities to modify RIs
- Potential to sell on RI marketplace

**Action items:**
- Modify under-utilized RIs to match actual usage
- Sell unused RIs on marketplace
- Adjust instance types to match RI coverage
- Implement RI utilization alerts

**Business impact:** Maximizes ROI on RI investments, prevents wasted commitments

---

### Use Case 28: RDS Reserved Instance Strategy
**Business Context:** RDS costs high, need commitment-based savings

**Prompt:**
```
Analyze RDS on-demand costs for the last 6 months. Identify databases running consistently that should be covered by RDS Reserved Instances. Show potential savings
```

**What it solves:** Reduces RDS costs through reservations

**Expected insights:**
- RDS instances eligible for RIs
- Potential savings (up to 69%)
- Optimal RI term and payment option
- Multi-AZ vs Single-AZ considerations

**Action items:**
- Purchase RDS RIs for production databases
- Consider 3-year RIs for stable workloads
- Use All Upfront payment for maximum savings
- Monitor RI coverage monthly

**Business impact:** 40-69% RDS savings, typical savings $15K-$120K annually

---

### Use Case 29: Spot Instance Opportunity Analysis
**Business Context:** Want to reduce costs for fault-tolerant workloads

**Prompt:**
```
Identify EC2 workloads suitable for Spot Instances: batch processing, CI/CD, data processing, and stateless applications. Show potential savings from migrating to Spot (up to 90% discount)
```

**What it solves:** Massive savings for interruptible workloads

**Expected insights:**
- Workloads suitable for Spot
- Current on-demand costs
- Potential Spot savings (70-90%)
- Spot interruption risk by instance type

**Action items:**
- Migrate batch jobs to Spot
- Use Spot for CI/CD runners
- Implement Spot Fleet with diversification
- Use Spot for Kubernetes worker nodes

**Business impact:** 70-90% savings on eligible workloads, typical savings $30K-$250K annually

---

### Use Case 30: Savings Plans vs Reserved Instances Decision
**Business Context:** Confused about whether to buy Savings Plans or Reserved Instances

**Prompt:**
```
Compare potential savings from Compute Savings Plans vs EC2 Reserved Instances for our workload mix. Show flexibility benefits, commitment requirements, and total savings for each option
```

**What it solves:** Optimal commitment strategy decision

**Expected insights:**
- Savings comparison: SP vs RI
- Flexibility benefits of each option
- Optimal mix of both
- Risk assessment for commitments

**Action items:**
- Use Savings Plans for dynamic workloads
- Use RIs for predictable, specific instance types
- Combine both for maximum savings
- Start with shorter commitments

**Business impact:** Optimized commitment strategy, 50-70% compute savings

---

## Cost Anomaly Detection

### Use Case 31: Daily Cost Anomaly Alerts
**Business Context:** Need to catch cost spikes before they become expensive problems

**Prompt:**
```
Analyze daily costs for the last 30 days and identify any days with costs exceeding 20% above the 30-day average. Show which services caused the anomalies
```

**What it solves:** Early detection of cost anomalies

**Expected insights:**
- Days with unusual cost spikes
- Services causing anomalies
- Root cause indicators
- Trend vs one-time spike

**Action items:**
- Investigate root cause of anomalies
- Set up automated anomaly alerts
- Implement cost controls
- Create incident response procedures

**Business impact:** Prevents runaway costs, typical savings $10K-$100K per caught anomaly

---

### Use Case 32: Service-Level Cost Anomaly Detection
**Business Context:** Need granular anomaly detection per service

**Prompt:**
```
For each AWS service, compare this week's costs to the previous 4-week average. Flag services with >30% cost increase and identify the specific usage types driving the increase
```

**What it solves:** Service-specific cost anomaly detection

**Expected insights:**
- Services with abnormal cost growth
- Specific usage types causing increases
- Whether increase is justified
- Potential misconfigurations

**Action items:**
- Investigate flagged services
- Check for resource leaks or misconfigurations
- Validate if increase is expected
- Implement service-level budgets

**Business impact:** Faster anomaly detection, prevents cost overruns

---

### Use Case 33: Unexpected Data Transfer Spike
**Business Context:** Data transfer costs suddenly tripled this week

**Prompt:**
```
Compare data transfer costs this week vs last 4 weeks by service and transfer type. Identify which services are transferring more data and to where (internet, cross-region, cross-AZ)
```

**What it solves:** Identifies root cause of data transfer spikes

**Expected insights:**
- Services with increased data transfer
- Transfer destinations (internet, regions, AZs)
- Potential data leaks or misconfigurations
- Application behavior changes

**Action items:**
- Investigate application changes
- Check for data exfiltration
- Optimize data transfer patterns
- Implement transfer monitoring

**Business impact:** Prevents expensive data transfer bills, typical savings $5K-$50K per incident

---

### Use Case 34: Lambda Invocation Spike Investigation
**Business Context:** Lambda costs increased 5x overnight

**Prompt:**
```
Compare Lambda invocation counts and costs for the last 7 days. Identify functions with abnormal invocation spikes and analyze error rates to determine if spike is legitimate traffic or a bug
```

**What it solves:** Identifies Lambda cost anomalies and root causes

**Expected insights:**
- Functions with invocation spikes
- Error rates during spike
- Whether spike is legitimate or bug-induced
- Potential infinite loops or retry storms

**Action items:**
- Fix bugs causing excessive invocations
- Implement rate limiting
- Add circuit breakers
- Optimize function efficiency

**Business impact:** Prevents Lambda cost explosions, typical savings $5K-$50K per incident

---

### Use Case 35: Storage Growth Anomaly Detection
**Business Context:** S3 storage costs growing faster than expected

**Prompt:**
```
Analyze S3 storage growth over the last 90 days by bucket. Identify buckets with >50% growth in the last month and determine if growth is expected or indicates a problem
```

**What it solves:** Detects unexpected storage growth

**Expected insights:**
- Buckets with rapid growth
- Growth rate trends
- Potential data retention issues
- Unnecessary data accumulation

**Action items:**
- Investigate rapid growth causes
- Implement lifecycle policies
- Delete unnecessary data
- Set up storage growth alerts

**Business impact:** Prevents storage cost explosions, typical savings $10K-$80K annually

---

### Use Case 36: API Gateway Cost Spike Analysis
**Business Context:** API Gateway costs suddenly increased significantly

**Prompt:**
```
Compare API Gateway request counts and costs for the last 14 days. Identify APIs with unusual traffic spikes and correlate with error rates to determine if spike is legitimate or attack
```

**What it solves:** Identifies API cost anomalies and potential attacks

**Expected insights:**
- APIs with traffic spikes
- Request patterns (legitimate vs attack)
- Error rates during spike
- Geographic distribution of requests

**Action items:**
- Implement rate limiting and throttling
- Block malicious traffic
- Optimize API efficiency
- Consider CloudFront caching

**Business impact:** Prevents API abuse costs, typical savings $5K-$40K per incident

---

## Multi-Account & Team Cost Management

### Use Case 37: Cross-Account Cost Comparison
**Business Context:** Managing 20+ AWS accounts, need to compare costs across accounts

**Prompt:**
```
Show costs for all AWS accounts in our organization for the last month. Rank accounts by total cost and identify accounts with unusual cost patterns or growth
```

**What it solves:** Multi-account cost visibility and governance

**Expected insights:**
- Cost per account
- Accounts with highest costs
- Accounts with unusual growth
- Cost distribution across organization

**Action items:**
- Investigate high-cost accounts
- Implement account-level budgets
- Standardize cost controls
- Consolidate underutilized accounts

**Business impact:** Organization-wide cost visibility, 15-25% savings through governance

---

### Use Case 38: Team-Based Cost Allocation
**Business Context:** Multiple teams sharing AWS accounts, need accurate cost attribution

**Prompt:**
```
Break down costs by Team tag for the last quarter. Show cost per team, cost trends, and identify teams exceeding their allocated budgets
```

**What it solves:** Team-level cost accountability

**Expected insights:**
- Cost per team
- Teams over budget
- Cost trends by team
- Untagged resources by team

**Action items:**
- Send cost reports to team leads
- Implement team budgets and alerts
- Enforce tagging policies
- Conduct team cost reviews

**Business impact:** Team accountability drives 20-30% cost reduction

---

### Use Case 39: Sandbox Account Cost Control
**Business Context:** Developer sandbox accounts accumulating unexpected costs

**Prompt:**
```
Show costs for all sandbox/dev accounts in the last month. Identify accounts exceeding $500/month and resources running longer than 7 days
```

**What it solves:** Controls costs in development environments

**Expected insights:**
- Sandbox accounts with high costs
- Long-running dev resources
- Forgotten experiments
- Opportunities for auto-cleanup

**Action items:**
- Implement auto-shutdown for sandbox resources
- Set strict budget limits on sandbox accounts
- Require resource expiration tags
- Regular sandbox cleanup

**Business impact:** 60-80% reduction in sandbox costs, typical savings $20K-$100K annually

---

### Use Case 40: Cost Center Reporting
**Business Context:** Finance requires cost center allocation for accounting

**Prompt:**
```
Generate cost report by CostCenter tag for the last month. Include breakdown by service and environment. Identify untagged resources that need cost center assignment
```

**What it solves:** Financial reporting and cost center allocation

**Expected insights:**
- Cost per cost center
- Service breakdown per cost center
- Untagged resources
- Cost center budget compliance

**Action items:**
- Tag all resources with cost centers
- Automate cost center reporting
- Implement cost center budgets
- Monthly cost center reviews

**Business impact:** Accurate financial reporting, improved cost governance

---

### Use Case 41: Shared Services Cost Allocation
**Business Context:** Shared infrastructure costs need to be allocated to consuming teams

**Prompt:**
```
Identify shared services costs (networking, security, monitoring) and allocate proportionally to consuming teams based on their usage metrics or resource counts
```

**What it solves:** Fair allocation of shared infrastructure costs

**Expected insights:**
- Total shared services costs
- Allocation methodology
- Cost per consuming team
- Fairness of allocation

**Action items:**
- Implement usage-based allocation
- Communicate allocation methodology
- Regular allocation reviews
- Optimize shared services

**Business impact:** Fair cost distribution, improved cost awareness

---

### Use Case 42: Environment Cost Comparison
**Business Context:** Need to ensure non-production environments aren't as expensive as production

**Prompt:**
```
Compare costs across environments (production, staging, development, testing) for the last month. Show cost ratios and identify non-production environments that are over-provisioned
```

**What it solves:** Right-sizes non-production environments

**Expected insights:**
- Cost per environment
- Production vs non-production ratio
- Over-provisioned non-prod environments
- Optimization opportunities

**Action items:**
- Right-size non-production environments
- Implement auto-shutdown for dev/test
- Use smaller instance types in non-prod
- Share non-prod resources across teams

**Business impact:** 50-70% non-production cost reduction, typical savings $30K-$200K annually

---

## Forecasting & Budget Planning

### Use Case 43: Monthly Cost Forecast
**Business Context:** Need to predict next month's AWS bill for budget planning

**Prompt:**
```
Based on the last 6 months of cost trends, forecast next month's AWS costs by service. Include confidence intervals and identify services with high forecast uncertainty
```

**What it solves:** Accurate monthly budget forecasting

**Expected insights:**
- Predicted next month costs
- Service-level forecasts
- Forecast confidence levels
- Potential cost surprises

**Action items:**
- Adjust budgets based on forecast
- Investigate high-uncertainty services
- Plan for predicted cost increases
- Implement cost controls

**Business impact:** Accurate budgeting, prevents budget surprises

---

### Use Case 44: Quarterly Budget Planning
**Business Context:** CFO needs Q1 2026 AWS budget estimates

**Prompt:**
```
Forecast Q1 2026 AWS costs based on historical trends, planned projects, and expected growth. Break down by service category and include best-case, expected, and worst-case scenarios
```

**What it solves:** Quarterly budget planning with scenarios

**Expected insights:**
- Q1 cost forecast with scenarios
- Impact of planned projects
- Growth assumptions
- Risk factors

**Action items:**
- Present budget scenarios to leadership
- Secure budget approval
- Plan optimization initiatives
- Set quarterly cost targets

**Business impact:** Realistic budget planning, executive alignment

---

### Use Case 45: Annual Cost Projection
**Business Context:** Board requires 2026 annual AWS budget for strategic planning

**Prompt:**
```
Project 2026 annual AWS costs based on business growth plans, new product launches, and historical cost trends. Include monthly breakdown and major cost drivers
```

**What it solves:** Annual strategic budget planning

**Expected insights:**
- Annual cost projection
- Monthly cost distribution
- Impact of business initiatives
- Major cost drivers

**Action items:**
- Align with business growth plans
- Identify optimization opportunities
- Secure annual budget approval
- Set annual cost targets

**Business impact:** Strategic financial planning, informed business decisions

---

### Use Case 46: Product Launch Cost Impact
**Business Context:** Launching new product feature, need to estimate AWS cost impact

**Prompt:**
```
Estimate AWS cost impact of launching new video streaming feature based on expected user adoption (100K users in month 1, growing to 500K by month 6). Include compute, storage, and data transfer costs
```

**What it solves:** Product launch cost planning

**Expected insights:**
- Month-by-month cost projections
- Cost per user metrics
- Infrastructure requirements
- Break-even analysis

**Action items:**
- Budget for product launch
- Plan infrastructure scaling
- Set cost per user targets
- Monitor actual vs projected costs

**Business impact:** Informed product decisions, prevents cost surprises

---

### Use Case 47: Seasonal Cost Planning
**Business Context:** E-commerce business with seasonal traffic (Black Friday, holidays)

**Prompt:**
```
Analyze historical costs during peak seasons (Q4) vs normal periods. Forecast Q4 2025 costs accounting for 3x traffic increase during November-December
```

**What it solves:** Seasonal capacity and cost planning

**Expected insights:**
- Historical seasonal cost patterns
- Peak vs normal cost ratios
- Q4 cost forecast
- Capacity requirements

**Action items:**
- Budget for seasonal peaks
- Plan auto-scaling strategies
- Consider Spot instances for peaks
- Optimize for cost efficiency

**Business impact:** Prepared for seasonal demand, optimized peak costs

---

## Developer Cost-Aware Applications

### Use Case 48: Cost Per API Request Analysis
**Business Context:** Need to understand unit economics of API operations

**Prompt:**
```
Calculate cost per API request for our main API endpoints. Include Lambda execution, API Gateway, database queries, and data transfer costs. Identify most expensive endpoints
```

**What it solves:** API-level cost visibility and optimization

**Expected insights:**
- Cost per API request by endpoint
- Most expensive operations
- Cost breakdown by component
- Optimization opportunities

**Action items:**
- Optimize expensive endpoints
- Implement caching for costly operations
- Consider pricing strategy
- Set cost per request targets

**Business impact:** Improved unit economics, informed pricing decisions

---

### Use Case 49: Feature-Level Cost Attribution
**Business Context:** Product team needs to understand cost of each product feature

**Prompt:**
```
Allocate AWS costs to product features based on resource tags and usage patterns. Show cost per feature and cost trends over time
```

**What it solves:** Feature-level cost visibility for product decisions

**Expected insights:**
- Cost per product feature
- Most expensive features
- Feature cost trends
- ROI per feature

**Action items:**
- Optimize expensive features
- Inform feature prioritization
- Consider feature pricing
- Sunset unprofitable features

**Business impact:** Data-driven product decisions, improved profitability

---

### Use Case 50: Customer Cost Analysis
**Business Context:** SaaS business needs to understand cost per customer for profitability

**Prompt:**
```
Calculate AWS cost per customer based on resource usage tagged with customer IDs. Identify high-cost customers and compare against their subscription revenue
```

**What it solves:** Customer-level profitability analysis

**Expected insights:**
- Cost per customer
- Unprofitable customers
- Cost distribution across customer base
- Opportunities for tiered pricing

**Action items:**
- Optimize for high-cost customers
- Implement usage-based pricing
- Set resource limits per tier
- Identify upsell opportunities

**Business impact:** Improved customer profitability, informed pricing strategy

---

## Implementation Roadmap

### Phase 1: Foundation (Weeks 1-4)
**Goal:** Establish cost visibility and governance

**Priority Use Cases:**
1. Use Case 1: Executive Monthly Cost Summary
2. Use Case 2: Department Cost Allocation
3. Use Case 6: Untagged Resource Cost Analysis
4. Use Case 17: Idle Resource Identification
5. Use Case 31: Daily Cost Anomaly Alerts

**Expected Outcomes:**
- Complete cost visibility
- Tagging compliance >80%
- Anomaly detection in place
- 10-15% quick wins from idle resources

---

### Phase 2: Quick Wins (Weeks 5-8)
**Goal:** Capture immediate cost savings

**Priority Use Cases:**
6. Use Case 9: EC2 Right-Sizing
7. Use Case 11: S3 Storage Class Optimization
8. Use Case 14: EBS Volume Optimization
9. Use Case 19: Elastic IP Cleanup
10. Use Case 21: Snapshot and AMI Cleanup

**Expected Outcomes:**
- 20-30% cost reduction in targeted areas
- $50K-$200K annual savings
- Optimized resource configurations

---

### Phase 3: Strategic Optimization (Weeks 9-16)
**Goal:** Implement commitment-based savings and advanced optimization

**Priority Use Cases:**
11. Use Case 25: Reserved Instance Coverage
12. Use Case 26: Savings Plans Recommendation
13. Use Case 10: RDS Database Optimization
14. Use Case 13: Data Transfer Cost Reduction
15. Use Case 22: CloudFront Optimization

**Expected Outcomes:**
- 40-60% savings on committed workloads
- $100K-$500K annual savings
- Optimized architecture for cost

---

### Phase 4: Continuous Optimization (Ongoing)
**Goal:** Maintain cost efficiency and prevent waste

**Priority Use Cases:**
16. Use Case 27: RI Utilization Monitoring
17. Use Case 32: Service-Level Anomaly Detection
18. Use Case 37: Cross-Account Cost Comparison
19. Use Case 43: Monthly Cost Forecasting
20. Use Case 48: Cost Per API Request

**Expected Outcomes:**
- Sustained cost efficiency
- Proactive cost management
- Cost-aware culture
- Continuous 5-10% annual improvements

---

## Success Metrics & KPIs

### Financial Metrics
1. **Total AWS Spend**: Track monthly and YoY trends
2. **Cost Savings Achieved**: Measure optimization impact
3. **Cost Avoidance**: Prevented cost increases
4. **ROI on Optimization Efforts**: Savings vs time invested

### Efficiency Metrics
5. **Cost per Customer**: Unit economics
6. **Cost per Transaction**: Operational efficiency
7. **Cost per Feature**: Product profitability
8. **Infrastructure Cost as % of Revenue**: Business efficiency

### Operational Metrics
9. **Tagging Compliance**: % of resources properly tagged
10. **RI/SP Coverage**: % of eligible spend covered
11. **RI/SP Utilization**: % of commitments utilized
12. **Idle Resource %**: Waste indicator

### Governance Metrics
13. **Budget Variance**: Actual vs planned spend
14. **Forecast Accuracy**: Prediction reliability
15. **Anomaly Detection Rate**: Issues caught proactively
16. **Time to Resolve Anomalies**: Response efficiency

---

## Cost Optimization Best Practices

### Tagging Strategy
**Essential Tags:**
- Environment (prod, staging, dev)
- Owner (team or individual)
- Project (project name)
- CostCenter (financial allocation)
- Application (application name)
- ExpirationDate (for temporary resources)

**Enforcement:**
- Automated tagging policies
- Tag compliance monitoring
- Deny resource creation without required tags
- Regular tag audits

---

### Budget Management
**Budget Hierarchy:**
1. **Organization Level**: Total AWS spend cap
2. **Account Level**: Per-account budgets
3. **Team Level**: Team-specific budgets
4. **Project Level**: Project-specific budgets

**Alert Thresholds:**
- 50% of budget: Informational
- 75% of budget: Warning
- 90% of budget: Critical
- 100% of budget: Emergency

---

### Automation Opportunities
**Auto-Shutdown:**
- Dev/test environments outside business hours
- Sandbox resources after 7 days
- Unused resources after 30 days

**Auto-Scaling:**
- Scale down non-prod during off-hours
- Scale up/down based on demand
- Use predictive scaling for known patterns

**Auto-Cleanup:**
- Old snapshots beyond retention
- Unattached EBS volumes after 7 days
- Unused AMIs after 90 days
- Old CloudWatch Logs beyond retention

---

### Cost Optimization Culture

**Developer Education:**
- Cost awareness training
- Cost-efficient architecture patterns
- Real-time cost feedback in CI/CD
- Cost impact of code changes

**Team Accountability:**
- Regular cost reviews with teams
- Cost targets per team
- Cost optimization OKRs
- Recognition for cost savings

**Executive Engagement:**
- Monthly cost reviews with leadership
- Quarterly cost optimization roadmap
- Annual cost efficiency targets
- Cost optimization as strategic priority

---

## Common Pitfalls to Avoid

### 1. Over-Optimization
**Problem:** Spending more time optimizing than the savings justify

**Solution:** Focus on high-impact optimizations first (80/20 rule)

### 2. Premature Commitments
**Problem:** Buying RIs/SPs before understanding usage patterns

**Solution:** Analyze 3-6 months of usage before commitments

### 3. Ignoring Non-Production Costs
**Problem:** Focusing only on production while dev/test waste money

**Solution:** Apply same rigor to all environments

### 4. Poor Tagging Discipline
**Problem:** Inconsistent tagging makes cost allocation impossible

**Solution:** Enforce tagging policies from day one

### 5. Reactive Cost Management
**Problem:** Only looking at costs when bill is surprisingly high

**Solution:** Proactive monitoring and regular reviews

### 6. Siloed Optimization
**Problem:** Each team optimizing independently without coordination

**Solution:** Centralized cost optimization team with cross-functional collaboration

### 7. Ignoring Reserved Instance Flexibility
**Problem:** Buying Standard RIs that can't adapt to changing needs

**Solution:** Start with Convertible RIs or Savings Plans for flexibility

### 8. Forgetting About Data Transfer
**Problem:** Focusing on compute while data transfer costs explode

**Solution:** Include data transfer in all architecture decisions

---

## Tools and Resources

### AWS Native Tools
- **AWS Cost Explorer**: Primary cost analysis tool
- **AWS Budgets**: Budget tracking and alerts
- **AWS Cost Anomaly Detection**: ML-powered anomaly detection
- **AWS Compute Optimizer**: Right-sizing recommendations
- **AWS Trusted Advisor**: Best practice checks including cost

### Third-Party Tools
- **CloudHealth**: Multi-cloud cost management
- **CloudCheckr**: Cost optimization and compliance
- **Spot.io**: Automated Spot instance management
- **ProsperOps**: Autonomous RI/SP management
- **Vantage**: Modern cloud cost platform

### Kiro CLI Integration
- Natural language cost queries
- Automated cost analysis
- Integration with AWS Cost Explorer API
- Custom cost reports and dashboards
- Scheduled cost reviews

---

## ROI Calculator

### Typical Savings by Category

| Optimization Area | Typical Savings | Implementation Effort | Payback Period |
|------------------|-----------------|----------------------|----------------|
| Idle Resources | 10-20% | Low | Immediate |
| Right-Sizing | 20-40% | Medium | 1-2 months |
| Storage Optimization | 40-60% | Low | Immediate |
| Reserved Instances | 40-72% | Low | 3-12 months |
| Savings Plans | 50-66% | Low | 3-12 months |
| Spot Instances | 70-90% | Medium-High | 1-3 months |
| Data Transfer | 30-50% | Medium | 2-4 months |
| Non-Prod Optimization | 50-70% | Medium | 1-2 months |

### Example ROI Calculation

**Scenario:** $500K annual AWS spend

**Phase 1 (Months 1-2):**
- Idle resource cleanup: $50K savings (10%)
- EBS/Snapshot optimization: $20K savings (4%)
- **Total: $70K annual savings**

**Phase 2 (Months 3-6):**
- EC2 right-sizing: $80K savings (16%)
- S3 storage optimization: $30K savings (6%)
- RDS optimization: $40K savings (8%)
- **Total: $150K annual savings**

**Phase 3 (Months 7-12):**
- Reserved Instances: $120K savings (24%)
- Savings Plans: $60K savings (12%)
- **Total: $180K annual savings**

**Year 1 Total Savings: $400K (80% reduction)**
**Ongoing Annual Savings: $350K+ (70%+ reduction)**

---

## Conclusion

These 50 real-world use cases provide a comprehensive framework for AWS cost optimization. The key to success is:

1. **Start with visibility**: You can't optimize what you can't measure
2. **Focus on high-impact wins**: 80/20 rule applies to cost optimization
3. **Build a cost-aware culture**: Make cost optimization everyone's responsibility
4. **Automate everything**: Manual processes don't scale
5. **Continuous improvement**: Cost optimization is ongoing, not one-time

By following this guide and implementing these use cases systematically, organizations typically achieve:
- **30-50% cost reduction in Year 1**
- **Sustained 10-15% annual improvements**
- **Improved unit economics and profitability**
- **Better resource utilization and efficiency**
- **Data-driven infrastructure decisions**

Remember: Every dollar saved on AWS is a dollar that can be invested in innovation, product development, or bottom-line profit. Cost optimization isn't just about reducing spend—it's about maximizing the value of every dollar spent.

---

## Getting Started Checklist

### Week 1: Assessment
- [ ] Run Use Case 1: Executive Monthly Cost Summary
- [ ] Run Use Case 2: Department Cost Allocation
- [ ] Run Use Case 6: Untagged Resource Analysis
- [ ] Establish baseline metrics
- [ ] Identify quick wins

### Week 2: Quick Wins
- [ ] Run Use Case 17: Idle Resource Identification
- [ ] Run Use Case 19: Elastic IP Cleanup
- [ ] Run Use Case 21: Snapshot Cleanup
- [ ] Implement findings
- [ ] Measure savings

### Week 3: Right-Sizing
- [ ] Run Use Case 9: EC2 Right-Sizing
- [ ] Run Use Case 14: EBS Optimization
- [ ] Run Use Case 10: RDS Optimization
- [ ] Create implementation plan
- [ ] Schedule changes

### Week 4: Monitoring
- [ ] Run Use Case 31: Daily Anomaly Detection
- [ ] Set up budget alerts
- [ ] Implement tagging policies
- [ ] Schedule regular reviews
- [ ] Document processes

### Month 2+: Strategic Optimization
- [ ] Analyze commitment opportunities (Use Cases 25-30)
- [ ] Implement Savings Plans/RIs
- [ ] Optimize data transfer (Use Case 13)
- [ ] Establish cost optimization culture
- [ ] Continuous improvement

---

**Ready to start optimizing? Begin with Use Case 1 and work through the checklist systematically. The savings will compound quickly!**


---

# 50 Additional Business-Relevant Cost Optimization Use Cases

Advanced scenarios for comprehensive cost management across enterprise AWS environments.

---

## Advanced Service Optimization

### Use Case 51: DynamoDB Cost Optimization
**Business Context:** DynamoDB costs high with inconsistent read/write patterns

**Prompt:**
```
Analyze DynamoDB costs for the last 30 days by table. Show provisioned vs on-demand pricing comparison, identify tables with low utilization (<50% of provisioned capacity), and calculate potential savings from switching to on-demand or auto-scaling
```

**What it solves:** Optimizes DynamoDB pricing model selection

**Expected insights:**
- Tables over-provisioned with capacity
- On-demand vs provisioned cost comparison
- Auto-scaling opportunities
- Storage costs vs throughput costs

**Action items:**
- Switch low-traffic tables to on-demand
- Implement auto-scaling for variable workloads
- Archive old data to S3
- Optimize GSI usage

**Business impact:** 40-60% DynamoDB cost reduction, typical savings $10K-$80K annually

---

### Use Case 52: Kinesis Stream Right-Sizing
**Business Context:** Kinesis Data Streams costs high, unsure if shard count is optimal

**Prompt:**
```
Show Kinesis Data Streams costs by stream for the last month. Analyze incoming data rate, shard utilization, and identify streams with under-utilized shards or opportunities to merge shards
```

**What it solves:** Right-sizes Kinesis stream capacity

**Expected insights:**
- Shard utilization percentages
- Over-provisioned streams
- Opportunities for shard merging
- Cost per GB ingested

**Action items:**
- Merge under-utilized shards
- Implement auto-scaling for shards
- Consider Kinesis Data Firehose for simpler use cases
- Optimize retention periods

**Business impact:** 30-50% Kinesis cost reduction, typical savings $5K-$40K annually

---

### Use Case 53: SQS Queue Cost Analysis
**Business Context:** SQS costs increasing with message volume growth

**Prompt:**
```
Analyze SQS costs for the last 90 days. Show cost per queue, message volume trends, and identify queues with high empty receive requests (wasted API calls). Calculate cost efficiency per million messages
```

**What it solves:** Optimizes SQS usage patterns and reduces waste

**Expected insights:**
- Queues with excessive empty receives
- Cost per million messages
- Long polling vs short polling efficiency
- Dead letter queue costs

**Action items:**
- Implement long polling to reduce empty receives
- Optimize consumer polling intervals
- Batch message operations
- Clean up unused queues

**Business impact:** 40-60% SQS cost reduction through efficiency improvements

---

### Use Case 54: SNS Topic Cost Optimization
**Business Context:** SNS costs growing with notification volume

**Prompt:**
```
Show SNS costs by topic for the last month. Analyze message volume, delivery attempts, and identify topics with high failure rates causing retry costs. Compare SNS vs alternative notification methods
```

**What it solves:** Reduces SNS costs through optimization and alternatives

**Expected insights:**
- Most expensive topics
- Failed delivery retry costs
- Message filtering opportunities
- Alternative delivery methods

**Action items:**
- Implement message filtering to reduce deliveries
- Fix failing subscriptions
- Batch notifications where possible
- Consider EventBridge for complex routing

**Business impact:** 30-40% SNS cost reduction, typical savings $3K-$20K annually

---

### Use Case 55: Step Functions Execution Cost Analysis
**Business Context:** Step Functions costs high with complex workflows

**Prompt:**
```
Analyze Step Functions costs for the last month by state machine. Show execution count, average duration, state transitions, and identify workflows with excessive state transitions or long-running executions
```

**What it solves:** Optimizes workflow design for cost efficiency

**Expected insights:**
- Most expensive state machines
- State transition counts
- Long-running workflow costs
- Optimization opportunities

**Action items:**
- Reduce unnecessary state transitions
- Implement Express Workflows for high-volume
- Optimize wait states
- Batch operations where possible

**Business impact:** 40-60% Step Functions cost reduction through workflow optimization

---

### Use Case 56: EFS Storage Cost Optimization
**Business Context:** Elastic File System costs growing with data accumulation

**Prompt:**
```
Show EFS file system costs for the last quarter. Analyze storage by storage class (Standard, Infrequent Access), access patterns, and calculate potential savings from lifecycle policies moving data to IA storage
```

**What it solves:** Optimizes EFS storage costs through tiering

**Expected insights:**
- Total EFS storage costs
- Data access patterns
- Files eligible for IA storage
- Lifecycle policy opportunities

**Action items:**
- Implement lifecycle policies for IA transition
- Delete unnecessary files
- Consider S3 for archival data
- Optimize throughput mode

**Business impact:** 50-70% EFS cost reduction, typical savings $5K-$30K annually

---

### Use Case 57: Glue Job Cost Optimization
**Business Context:** AWS Glue ETL jobs consuming significant budget

**Prompt:**
```
Analyze Glue job costs for the last month. Show cost per job, DPU hours consumed, job duration, and identify jobs with low DPU utilization or excessive runtime
```

**What it solves:** Optimizes Glue job configurations and efficiency

**Expected insights:**
- Most expensive Glue jobs
- DPU utilization rates
- Job duration trends
- Optimization opportunities

**Action items:**
- Right-size DPU allocation
- Optimize job scripts for efficiency
- Implement job bookmarks to avoid reprocessing
- Consider Glue Flex for non-urgent jobs

**Business impact:** 30-50% Glue cost reduction, typical savings $10K-$60K annually

---

### Use Case 58: Athena Query Cost Analysis
**Business Context:** Athena query costs high with data analysts running expensive queries

**Prompt:**
```
Show Athena query costs for the last month. Analyze data scanned per query, identify most expensive queries, and calculate potential savings from partitioning, compression, and columnar formats
```

**What it solves:** Reduces Athena costs through data optimization

**Expected insights:**
- Most expensive queries
- Data scanned per query
- Partitioning opportunities
- Format optimization potential

**Action items:**
- Implement table partitioning
- Convert to Parquet or ORC format
- Use compression
- Educate users on query optimization

**Business impact:** 60-80% Athena cost reduction, typical savings $5K-$40K annually

---

### Use Case 59: EMR Cluster Cost Optimization
**Business Context:** EMR clusters running for big data processing with high costs

**Prompt:**
```
Analyze EMR cluster costs for the last 90 days. Show cluster utilization, idle time, instance types used, and calculate potential savings from Spot instances, right-sizing, and auto-termination
```

**What it solves:** Optimizes EMR cluster configurations and usage

**Expected insights:**
- Cluster utilization rates
- Idle cluster costs
- Spot instance opportunities
- Right-sizing recommendations

**Action items:**
- Implement auto-termination for idle clusters
- Use Spot instances for task nodes (70-90% savings)
- Right-size core and master nodes
- Use EMR Managed Scaling

**Business impact:** 50-70% EMR cost reduction, typical savings $20K-$150K annually

---

### Use Case 60: SageMaker Training Cost Optimization
**Business Context:** Machine learning training costs high with frequent experiments

**Prompt:**
```
Show SageMaker training job costs for the last month. Analyze instance types used, training duration, and identify opportunities for Spot instances, managed Spot training, and instance right-sizing
```

**What it solves:** Reduces ML training costs through optimization

**Expected insights:**
- Most expensive training jobs
- Instance utilization during training
- Spot instance savings potential
- Training efficiency metrics

**Action items:**
- Use Managed Spot Training (70% savings)
- Right-size training instances
- Implement checkpointing for Spot
- Optimize training scripts

**Business impact:** 60-80% training cost reduction, typical savings $15K-$100K annually

---

## Container and Kubernetes Optimization

### Use Case 61: EKS Cluster Cost Breakdown
**Business Context:** EKS costs opaque, need visibility into cluster spending

**Prompt:**
```
Break down EKS cluster costs for the last month including control plane, worker nodes, data transfer, and load balancers. Show cost per namespace and identify optimization opportunities
```

**What it solves:** Provides granular EKS cost visibility

**Expected insights:**
- Control plane vs worker node costs
- Cost per namespace/team
- Over-provisioned resources
- Optimization opportunities

**Action items:**
- Right-size worker nodes
- Use Spot instances for non-critical workloads
- Implement cluster autoscaler
- Optimize pod resource requests

**Business impact:** 30-50% EKS cost reduction, typical savings $20K-$150K annually

---

### Use Case 62: Fargate vs EC2 Cost Comparison
**Business Context:** Deciding between Fargate and EC2 for container workloads

**Prompt:**
```
Compare costs of running current ECS workloads on Fargate vs EC2 launch type for the last month. Include compute costs, operational overhead, and break-even analysis
```

**What it solves:** Optimal container launch type selection

**Expected insights:**
- Fargate vs EC2 cost comparison
- Workloads better suited for each
- Break-even utilization points
- Operational cost considerations

**Action items:**
- Move steady-state workloads to EC2
- Keep variable workloads on Fargate
- Use Fargate Spot for fault-tolerant tasks
- Implement hybrid approach

**Business impact:** 30-50% container cost optimization through right launch type

---

### Use Case 63: Container Image Storage Costs
**Business Context:** ECR storage costs growing with image accumulation

**Prompt:**
```
Analyze ECR repository costs for the last quarter. Show storage per repository, image count, and identify old/unused images that can be deleted. Calculate savings from lifecycle policies
```

**What it solves:** Reduces ECR storage costs through cleanup

**Expected insights:**
- Total ECR storage costs
- Repositories with most images
- Old unused images
- Lifecycle policy opportunities

**Action items:**
- Implement lifecycle policies
- Delete untagged images
- Keep only last N versions
- Clean up old repositories

**Business impact:** 60-80% ECR cost reduction, typical savings $2K-$15K annually

---

### Use Case 64: Kubernetes Pod Right-Sizing
**Business Context:** Kubernetes pods over-provisioned with CPU/memory requests

**Prompt:**
```
Analyze actual CPU and memory usage vs requested resources for all pods in EKS clusters over the last 30 days. Identify pods with <30% utilization and calculate potential savings from right-sizing
```

**What it solves:** Optimizes pod resource allocations

**Expected insights:**
- Over-provisioned pods
- Actual vs requested resources
- Cluster capacity waste
- Right-sizing recommendations

**Action items:**
- Adjust pod resource requests/limits
- Implement Vertical Pod Autoscaler
- Use Horizontal Pod Autoscaler
- Optimize cluster bin packing

**Business impact:** 40-60% reduction in cluster costs through right-sizing

---

## Database and Analytics Optimization

### Use Case 65: Aurora Serverless vs Provisioned Cost Analysis
**Business Context:** Deciding between Aurora Serverless and provisioned for variable workloads

**Prompt:**
```
Compare costs of running current RDS Aurora databases on Serverless v2 vs provisioned instances for the last 90 days. Analyze usage patterns, scaling events, and calculate optimal configuration
```

**What it solves:** Optimal Aurora deployment model selection

**Expected insights:**
- Serverless vs provisioned cost comparison
- Usage pattern analysis
- Scaling frequency and costs
- Break-even points

**Action items:**
- Move variable workloads to Serverless v2
- Keep steady workloads on provisioned with RIs
- Optimize min/max ACU settings
- Implement auto-pause for dev databases

**Business impact:** 30-50% Aurora cost optimization, typical savings $15K-$100K annually

---

### Use Case 66: DocumentDB Cost Optimization
**Business Context:** DocumentDB costs high for MongoDB-compatible workloads

**Prompt:**
```
Analyze DocumentDB cluster costs for the last month. Show instance costs, storage costs, backup costs, and I/O costs. Compare against self-managed MongoDB on EC2 and identify optimization opportunities
```

**What it solves:** DocumentDB cost optimization and alternative evaluation

**Expected insights:**
- DocumentDB cost breakdown
- Instance utilization
- I/O cost patterns
- Self-managed comparison

**Action items:**
- Right-size instances
- Optimize I/O patterns
- Adjust backup retention
- Consider instance-based vs I/O-optimized

**Business impact:** 25-40% DocumentDB cost reduction, typical savings $10K-$60K annually

---

### Use Case 67: Neptune Graph Database Cost Analysis
**Business Context:** Neptune costs high for graph database workloads

**Prompt:**
```
Show Neptune cluster costs for the last quarter. Analyze instance types, storage growth, backup costs, and query patterns. Identify right-sizing opportunities and optimal instance configurations
```

**What it solves:** Neptune cost optimization

**Expected insights:**
- Instance utilization rates
- Storage growth trends
- Query performance vs cost
- Right-sizing opportunities

**Action items:**
- Right-size instances based on workload
- Optimize query patterns
- Adjust backup retention
- Consider read replicas strategically

**Business impact:** 30-45% Neptune cost reduction, typical savings $8K-$50K annually

---

### Use Case 68: Timestream Database Cost Optimization
**Business Context:** Timestream time-series database costs growing with IoT data

**Prompt:**
```
Analyze Timestream database costs for the last month. Show memory store vs magnetic store costs, data retention policies, and calculate savings from optimizing retention and query patterns
```

**What it solves:** Optimizes time-series data storage costs

**Expected insights:**
- Memory vs magnetic store costs
- Data retention efficiency
- Query cost patterns
- Optimization opportunities

**Action items:**
- Optimize memory store retention
- Move old data to magnetic store faster
- Implement data lifecycle policies
- Optimize query patterns

**Business impact:** 50-70% Timestream cost reduction, typical savings $5K-$35K annually

---

### Use Case 69: OpenSearch Service Cost Optimization
**Business Context:** OpenSearch (Elasticsearch) costs high for search and analytics

**Prompt:**
```
Show OpenSearch domain costs for the last month. Analyze instance types, storage types (EBS vs instance store), shard allocation, and identify over-provisioned domains or inefficient configurations
```

**What it solves:** OpenSearch cost and performance optimization

**Expected insights:**
- Domain utilization rates
- Storage type efficiency
- Shard allocation optimization
- Instance right-sizing opportunities

**Action items:**
- Right-size instances and storage
- Optimize shard count and size
- Use UltraWarm for older data
- Implement index lifecycle management

**Business impact:** 40-60% OpenSearch cost reduction, typical savings $15K-$90K annually

---

### Use Case 70: QuickSight User Cost Management
**Business Context:** QuickSight costs growing with user adoption

**Prompt:**
```
Analyze QuickSight costs by user type (Author, Reader) for the last quarter. Identify inactive users, optimal user tier allocation, and calculate savings from right-sizing user licenses
```

**What it solves:** Optimizes QuickSight licensing costs

**Expected insights:**
- Cost per user type
- Inactive user accounts
- User tier optimization
- Usage patterns

**Action items:**
- Remove inactive users
- Convert low-usage Authors to Readers
- Implement session-based pricing where appropriate
- Regular user access reviews

**Business impact:** 30-50% QuickSight cost reduction, typical savings $5K-$30K annually

---

## Networking and Content Delivery

### Use Case 71: VPC Endpoint Cost vs NAT Gateway Savings
**Business Context:** High NAT Gateway costs for AWS service access

**Prompt:**
```
Calculate current NAT Gateway data processing costs for AWS service traffic (S3, DynamoDB, etc.) in the last month. Compare against VPC Endpoint costs and show potential savings from implementing endpoints
```

**What it solves:** Reduces NAT Gateway costs through VPC Endpoints

**Expected insights:**
- NAT Gateway costs for AWS services
- VPC Endpoint cost comparison
- Potential savings per service
- ROI timeline

**Action items:**
- Implement VPC Endpoints for S3, DynamoDB
- Add endpoints for other AWS services
- Update route tables
- Monitor cost savings

**Business impact:** 60-80% reduction in NAT costs for AWS services, typical savings $10K-$60K annually

---

### Use Case 72: Direct Connect vs VPN Cost Analysis
**Business Context:** Evaluating Direct Connect vs VPN for hybrid connectivity

**Prompt:**
```
Compare costs of current Direct Connect connection vs VPN alternative for the last quarter. Include port hours, data transfer, and calculate break-even data volume for Direct Connect ROI
```

**What it solves:** Optimal hybrid connectivity selection

**Expected insights:**
- Direct Connect vs VPN cost comparison
- Data transfer volumes
- Break-even analysis
- Performance vs cost trade-offs

**Action items:**
- Use VPN for low-volume connections
- Use Direct Connect for high-volume (>5TB/month)
- Consider Direct Connect Gateway for multi-VPC
- Optimize data transfer patterns

**Business impact:** 30-50% connectivity cost optimization based on usage patterns

---

### Use Case 73: Transit Gateway Cost Optimization
**Business Context:** Transit Gateway costs high with many VPC attachments

**Prompt:**
```
Analyze Transit Gateway costs for the last month. Show attachment costs, data processing costs, and identify under-utilized attachments or opportunities to consolidate VPC connectivity
```

**What it solves:** Optimizes Transit Gateway usage and costs

**Expected insights:**
- Cost per attachment
- Data processing costs
- Under-utilized attachments
- Consolidation opportunities

**Action items:**
- Remove unused attachments
- Consolidate VPC connectivity where possible
- Optimize routing to reduce data processing
- Consider VPC peering for simple scenarios

**Business impact:** 25-40% Transit Gateway cost reduction, typical savings $5K-$35K annually

---

### Use Case 74: Route 53 Query Cost Analysis
**Business Context:** Route 53 query costs growing with traffic

**Prompt:**
```
Show Route 53 costs for the last month by hosted zone. Analyze query volume, query types, and identify opportunities for caching, alias records, or traffic policy optimization
```

**What it solves:** Reduces Route 53 query costs

**Expected insights:**
- Query volume by hosted zone
- Most expensive query types
- Caching opportunities
- Alias record benefits

**Action items:**
- Implement longer TTLs where appropriate
- Use alias records for AWS resources (free)
- Optimize health check frequency
- Consolidate hosted zones

**Business impact:** 30-50% Route 53 cost reduction, typical savings $2K-$15K annually

---

### Use Case 75: Global Accelerator Cost Justification
**Business Context:** Evaluating if Global Accelerator costs are justified

**Prompt:**
```
Analyze Global Accelerator costs vs benefits for the last quarter. Compare performance improvements, availability gains, and calculate cost per improved user experience metric
```

**What it solves:** ROI analysis for Global Accelerator

**Expected insights:**
- Total Global Accelerator costs
- Performance improvement metrics
- Availability improvements
- Cost-benefit analysis

**Action items:**
- Evaluate if benefits justify costs
- Consider CloudFront as alternative
- Optimize endpoint configurations
- Use for critical applications only

**Business impact:** Informed decision on Global Accelerator usage, potential 40-60% savings if alternative is better

---

## Security and Compliance Cost Optimization

### Use Case 76: GuardDuty Cost Management
**Business Context:** GuardDuty costs growing with data volume

**Prompt:**
```
Show GuardDuty costs for the last quarter by data source (VPC Flow Logs, DNS logs, CloudTrail). Analyze cost per GB and identify opportunities to optimize data sources or adjust monitoring scope
```

**What it solves:** Optimizes security monitoring costs

**Expected insights:**
- Cost by data source
- Data volume trends
- Cost per GB analyzed
- Optimization opportunities

**Action items:**
- Adjust VPC Flow Log sampling if appropriate
- Optimize CloudTrail logging
- Focus on critical accounts/regions
- Balance security vs cost

**Business impact:** 20-40% GuardDuty cost reduction while maintaining security posture

---

### Use Case 77: WAF Rule Cost Optimization
**Business Context:** AWS WAF costs high with many rules and requests

**Prompt:**
```
Analyze WAF costs for the last month. Show cost per web ACL, rule evaluation costs, and bot control costs. Identify redundant rules or opportunities to optimize rule efficiency
```

**What it solves:** Reduces WAF costs through rule optimization

**Expected insights:**
- Cost per web ACL
- Rule evaluation costs
- Bot control costs
- Rule efficiency analysis

**Action items:**
- Consolidate redundant rules
- Optimize rule order for efficiency
- Use managed rule groups strategically
- Implement rate limiting efficiently

**Business impact:** 30-50% WAF cost reduction, typical savings $5K-$30K annually

---

### Use Case 78: Secrets Manager vs Parameter Store Cost Comparison
**Business Context:** Deciding between Secrets Manager and Parameter Store for secrets

**Prompt:**
```
Compare costs of Secrets Manager vs Systems Manager Parameter Store for current secret storage needs. Analyze API call patterns, rotation requirements, and calculate optimal solution
```

**What it solves:** Optimal secrets management solution selection

**Expected insights:**
- Secrets Manager costs
- Parameter Store alternative costs
- Feature requirements vs costs
- Migration opportunities

**Action items:**
- Use Parameter Store for simple secrets
- Use Secrets Manager for rotation requirements
- Optimize API call patterns
- Implement caching

**Business impact:** 60-80% secrets storage cost reduction for simple use cases

---

### Use Case 79: KMS Key Usage Cost Analysis
**Business Context:** KMS API request costs growing with encryption usage

**Prompt:**
```
Show KMS costs for the last month by key. Analyze API request volume, identify high-cost keys, and calculate savings from data key caching and request optimization
```

**What it solves:** Reduces KMS API request costs

**Expected insights:**
- Cost per KMS key
- API request patterns
- Caching opportunities
- Optimization potential

**Action items:**
- Implement data key caching
- Reduce unnecessary encrypt/decrypt calls
- Consolidate keys where appropriate
- Use envelope encryption

**Business impact:** 50-70% KMS cost reduction, typical savings $3K-$20K annually

---

### Use Case 80: Config Rules Cost Optimization
**Business Context:** AWS Config costs high with many rules and resources

**Prompt:**
```
Analyze AWS Config costs for the last quarter. Show configuration item recording costs, rule evaluation costs, and identify opportunities to optimize scope or consolidate rules
```

**What it solves:** Optimizes compliance monitoring costs

**Expected insights:**
- Cost by component (recording, rules, snapshots)
- Resource types being recorded
- Rule evaluation frequency
- Optimization opportunities

**Action items:**
- Record only necessary resource types
- Consolidate similar rules
- Adjust evaluation frequency
- Use conformance packs efficiently

**Business impact:** 40-60% Config cost reduction while maintaining compliance

---

## Application and Development Services

### Use Case 81: CodeBuild Compute Cost Optimization
**Business Context:** CodeBuild costs high with frequent builds

**Prompt:**
```
Analyze CodeBuild costs for the last month by project. Show compute time, instance types used, and identify projects with excessive build times or over-provisioned compute
```

**What it solves:** Optimizes CI/CD build costs

**Expected insights:**
- Cost per project
- Build duration trends
- Instance type efficiency
- Optimization opportunities

**Action items:**
- Right-size build compute instances
- Optimize build scripts for speed
- Implement build caching
- Use ARM-based instances (Graviton)

**Business impact:** 30-50% CodeBuild cost reduction, typical savings $5K-$30K annually

---

### Use Case 82: CodePipeline Execution Cost Analysis
**Business Context:** CodePipeline costs growing with deployment frequency

**Prompt:**
```
Show CodePipeline costs for the last quarter. Analyze pipeline executions, action costs, and identify pipelines with excessive runs or opportunities to consolidate pipelines
```

**What it solves:** Optimizes CI/CD pipeline costs

**Expected insights:**
- Cost per pipeline
- Execution frequency
- Action costs breakdown
- Consolidation opportunities

**Action items:**
- Consolidate similar pipelines
- Optimize trigger conditions
- Use manual approvals strategically
- Implement pipeline caching

**Business impact:** 25-40% CodePipeline cost reduction, typical savings $3K-$20K annually

---

### Use Case 83: Amplify Hosting Cost Optimization
**Business Context:** Amplify hosting costs high for frontend applications

**Prompt:**
```
Analyze Amplify hosting costs for the last month. Show build minutes, hosting storage, and data transfer costs. Compare against alternative hosting options (S3+CloudFront)
```

**What it solves:** Optimal frontend hosting solution selection

**Expected insights:**
- Amplify cost breakdown
- Build minute consumption
- Alternative hosting costs
- Feature vs cost trade-offs

**Action items:**
- Consider S3+CloudFront for static sites
- Optimize build processes
- Implement build caching
- Use Amplify for complex requirements only

**Business impact:** 40-60% hosting cost reduction for simple static sites

---

### Use Case 84: AppSync API Cost Analysis
**Business Context:** AppSync GraphQL API costs growing with usage

**Prompt:**
```
Show AppSync API costs for the last month. Analyze query/mutation volume, data transfer, and real-time subscription costs. Identify expensive operations and optimization opportunities
```

**What it solves:** Optimizes GraphQL API costs

**Expected insights:**
- Cost per API
- Query complexity costs
- Subscription costs
- Caching opportunities

**Action items:**
- Implement caching for frequent queries
- Optimize resolver efficiency
- Batch operations where possible
- Use pagination for large datasets

**Business impact:** 30-50% AppSync cost reduction, typical savings $5K-$35K annually

---

### Use Case 85: EventBridge Event Cost Management
**Business Context:** EventBridge costs high with event volume

**Prompt:**
```
Analyze EventBridge costs for the last month by event bus. Show event volume, rule evaluations, and cross-region/cross-account event costs. Identify optimization opportunities
```

**What it solves:** Reduces event-driven architecture costs

**Expected insights:**
- Cost per event bus
- Event volume trends
- Rule evaluation costs
- Cross-region costs

**Action items:**
- Consolidate event buses where appropriate
- Optimize event filtering
- Reduce unnecessary events
- Batch events where possible

**Business impact:** 30-45% EventBridge cost reduction, typical savings $3K-$25K annually

---

## Media and Content Services

### Use Case 86: MediaConvert Transcoding Cost Optimization
**Business Context:** Video transcoding costs high with MediaConvert

**Prompt:**
```
Show MediaConvert costs for the last quarter. Analyze job duration, output formats, and calculate savings from optimizing presets, using accelerated transcoding selectively, or alternative solutions
```

**What it solves:** Optimizes video transcoding costs

**Expected insights:**
- Cost per job
- Transcoding duration
- Output format efficiency
- Acceleration costs vs benefits

**Action items:**
- Optimize transcoding presets
- Use accelerated transcoding for urgent jobs only
- Implement adaptive bitrate efficiently
- Consider batch processing

**Business impact:** 30-50% transcoding cost reduction, typical savings $10K-$80K annually

---

### Use Case 87: S3 Transfer Acceleration Cost Analysis
**Business Context:** Using S3 Transfer Acceleration, need to verify ROI

**Prompt:**
```
Compare S3 Transfer Acceleration costs vs standard S3 uploads for the last month. Analyze transfer speeds, user locations, and calculate if acceleration benefits justify the costs
```

**What it solves:** ROI analysis for Transfer Acceleration

**Expected insights:**
- Acceleration costs vs benefits
- Speed improvements achieved
- Geographic distribution of users
- Cost-benefit analysis

**Action items:**
- Use acceleration for distant users only
- Disable for same-region uploads
- Implement conditional acceleration
- Monitor performance improvements

**Business impact:** 40-60% reduction in unnecessary acceleration costs

---

### Use Case 88: CloudFront Function vs Lambda@Edge Cost Comparison
**Business Context:** Deciding between CloudFront Functions and Lambda@Edge

**Prompt:**
```
Compare costs of CloudFront Functions vs Lambda@Edge for current edge computing needs. Analyze invocation volume, execution time, and feature requirements
```

**What it solves:** Optimal edge computing solution selection

**Expected insights:**
- CloudFront Functions vs Lambda@Edge costs
- Invocation patterns
- Feature requirements
- Cost per million invocations

**Action items:**
- Use CloudFront Functions for simple logic (cheaper)
- Use Lambda@Edge for complex requirements
- Optimize function execution time
- Implement caching where possible

**Business impact:** 70-90% cost reduction by using CloudFront Functions where appropriate

---

## IoT and Edge Computing

### Use Case 89: IoT Core Message Cost Optimization
**Business Context:** IoT Core messaging costs high with device fleet

**Prompt:**
```
Analyze IoT Core costs for the last month. Show message volume, connectivity costs, and rules engine costs. Identify devices with excessive messaging or opportunities to batch messages
```

**What it solves:** Optimizes IoT messaging costs

**Expected insights:**
- Cost per device
- Message volume patterns
- Rules engine costs
- Batching opportunities

**Action items:**
- Implement message batching
- Optimize message frequency
- Use device shadows efficiently
- Consolidate rules

**Business impact:** 40-60% IoT Core cost reduction, typical savings $5K-$40K annually

---

### Use Case 90: Greengrass Core Device Cost Analysis
**Business Context:** Greengrass edge computing costs with device deployments

**Prompt:**
```
Show Greengrass costs for the last quarter including core device hours, component deployments, and data transfer. Analyze cost per device and identify optimization opportunities
```

**What it solves:** Optimizes edge computing costs

**Expected insights:**
- Cost per core device
- Deployment frequency costs
- Data transfer patterns
- Optimization opportunities

**Action items:**
- Optimize component deployments
- Reduce unnecessary data sync
- Batch deployments
- Right-size device resources

**Business impact:** 30-50% Greengrass cost reduction, typical savings $8K-$50K annually

---

## Backup and Disaster Recovery

### Use Case 91: AWS Backup Cost Optimization
**Business Context:** AWS Backup costs growing with data protection needs

**Prompt:**
```
Analyze AWS Backup costs for the last quarter. Show backup storage costs by resource type, backup frequency, and retention. Identify over-retention or unnecessary backups
```

**What it solves:** Optimizes backup costs and retention

**Expected insights:**
- Backup storage costs by resource
- Retention policy efficiency
- Unnecessary backups
- Lifecycle opportunities

**Action items:**
- Optimize retention policies
- Move old backups to cold storage
- Eliminate redundant backups
- Implement lifecycle transitions

**Business impact:** 50-70% backup cost reduction, typical savings $10K-$60K annually

---

### Use Case 92: Disaster Recovery Cost Optimization
**Business Context:** DR environment costs high with pilot light or warm standby

**Prompt:**
```
Analyze disaster recovery environment costs for the last quarter. Compare pilot light, warm standby, and hot standby costs. Calculate optimal DR strategy based on RTO/RPO requirements
```

**What it solves:** Optimizes DR costs while meeting requirements

**Expected insights:**
- Current DR costs
- DR strategy cost comparison
- RTO/RPO vs cost trade-offs
- Optimization opportunities

**Action items:**
- Right-size DR resources
- Use pilot light for non-critical systems
- Implement automated DR testing
- Optimize backup strategies

**Business impact:** 40-60% DR cost reduction, typical savings $20K-$150K annually

---

### Use Case 93: Cross-Region Replication Cost Analysis
**Business Context:** S3 and RDS cross-region replication costs high

**Prompt:**
```
Show cross-region replication costs for S3 and RDS for the last month. Analyze data transfer volumes, storage costs in secondary regions, and evaluate if replication is necessary for all data
```

**What it solves:** Optimizes replication costs

**Expected insights:**
- Replication data transfer costs
- Secondary region storage costs
- Replication necessity by resource
- Selective replication opportunities

**Action items:**
- Implement selective replication
- Use S3 Replication Time Control only when needed
- Optimize RDS replica configurations
- Consider backup-based DR for non-critical data

**Business impact:** 40-60% replication cost reduction, typical savings $15K-$100K annually

---

## Advanced Cost Allocation and Reporting

### Use Case 94: Kubernetes Cost Allocation by Namespace
**Business Context:** Need to allocate EKS costs to teams using namespaces

**Prompt:**
```
Allocate EKS cluster costs to namespaces based on resource usage (CPU, memory, storage) for the last month. Show cost per namespace and compare against team budgets
```

**What it solves:** Accurate Kubernetes cost allocation

**Expected insights:**
- Cost per namespace/team
- Resource usage patterns
- Teams over budget
- Shared resource costs

**Action items:**
- Implement namespace resource quotas
- Charge back costs to teams
- Set namespace budgets
- Optimize resource requests

**Business impact:** Team accountability drives 20-30% cost reduction

---

### Use Case 95: Microservices Cost Attribution
**Business Context:** Need to understand cost per microservice

**Prompt:**
```
Allocate AWS costs to microservices based on resource tags and usage patterns. Show cost per service including compute, storage, networking, and shared infrastructure allocation
```

**What it solves:** Microservice-level cost visibility

**Expected insights:**
- Cost per microservice
- Most expensive services
- Shared infrastructure allocation
- Optimization priorities

**Action items:**
- Optimize expensive microservices
- Right-size service resources
- Consolidate low-traffic services
- Implement service cost budgets

**Business impact:** Service-level accountability, 15-25% cost reduction

---

### Use Case 96: Customer Tenant Cost Isolation
**Business Context:** Multi-tenant SaaS needs per-customer cost tracking

**Prompt:**
```
Allocate AWS costs to customer tenants based on resource tagging and usage metrics. Calculate cost per tenant and compare against revenue to identify unprofitable customers
```

**What it solves:** Customer-level profitability analysis

**Expected insights:**
- Cost per customer tenant
- Unprofitable customers
- Resource usage patterns
- Pricing optimization opportunities

**Action items:**
- Implement usage-based pricing
- Set resource limits per tier
- Optimize for high-cost customers
- Identify upsell opportunities

**Business impact:** Improved customer profitability, informed pricing decisions

---

### Use Case 97: API Cost Per Endpoint Analysis
**Business Context:** Need to understand profitability of different API endpoints

**Prompt:**
```
Calculate cost per API endpoint including Lambda execution, API Gateway, database queries, and data transfer. Identify most expensive endpoints and compare against usage/revenue
```

**What it solves:** Endpoint-level cost visibility and optimization

**Expected insights:**
- Cost per endpoint
- Most expensive operations
- Cost vs usage correlation
- Optimization opportunities

**Action items:**
- Optimize expensive endpoints
- Implement caching for costly operations
- Consider rate limiting
- Adjust pricing if needed

**Business impact:** Improved API profitability, data-driven optimization

---

### Use Case 98: Feature Flag Cost Impact
**Business Context:** Need to understand cost impact of feature flags

**Prompt:**
```
Analyze costs associated with feature flag variations for the last month. Compare costs between control and treatment groups to understand feature cost impact
```

**What it solves:** Feature cost impact analysis

**Expected insights:**
- Cost per feature variation
- Feature cost impact
- A/B test cost implications
- ROI of features

**Action items:**
- Optimize expensive features
- Inform feature rollout decisions
- Calculate feature ROI
- Sunset costly low-value features

**Business impact:** Data-driven feature decisions, improved profitability

---

### Use Case 99: Compliance Cost Allocation
**Business Context:** Need to track costs of compliance requirements (HIPAA, PCI-DSS, SOC2)

**Prompt:**
```
Allocate costs of compliance-related resources (encryption, logging, monitoring, auditing) for the last quarter. Show compliance overhead as percentage of total costs
```

**What it solves:** Compliance cost visibility

**Expected insights:**
- Total compliance costs
- Compliance overhead percentage
- Cost by compliance requirement
- Optimization opportunities

**Action items:**
- Optimize compliance resource usage
- Consolidate compliance tools
- Automate compliance processes
- Balance compliance vs cost

**Business impact:** Optimized compliance costs while maintaining requirements

---

### Use Case 100: Shadow IT Cost Discovery
**Business Context:** Discovering and managing untracked AWS resource usage

**Prompt:**
```
Identify AWS resources without proper tagging or ownership for the last month. Show costs of unmanaged resources by service and region. Flag potential shadow IT spending
```

**What it solves:** Shadow IT cost visibility and governance

**Expected insights:**
- Unmanaged resource costs
- Resources without ownership
- Potential shadow IT
- Governance gaps

**Action items:**
- Tag and assign ownership to resources
- Implement resource creation policies
- Conduct resource ownership audits
- Establish governance processes

**Business impact:** Improved governance, 10-20% cost reduction from eliminating waste

---

## Advanced Optimization Strategies

### Use Case 101: Graviton Migration ROI Analysis
**Business Context:** Evaluating migration to ARM-based Graviton instances

**Prompt:**
```
Compare costs of current x86 instances vs equivalent Graviton instances for the last month. Calculate potential savings, migration effort, and ROI timeline for Graviton adoption
```

**What it solves:** Graviton migration business case

**Expected insights:**
- Current x86 costs
- Graviton cost comparison (20-40% cheaper)
- Migration complexity assessment
- ROI timeline

**Action items:**
- Migrate compatible workloads to Graviton
- Test application compatibility
- Start with non-critical workloads
- Measure performance and cost savings

**Business impact:** 20-40% compute cost reduction, typical savings $30K-$250K annually

---

### Use Case 102: Multi-Cloud Cost Comparison
**Business Context:** Evaluating AWS costs vs other cloud providers

**Prompt:**
```
Compare AWS costs for current workloads against equivalent Azure and GCP pricing for the last quarter. Include compute, storage, networking, and managed services
```

**What it solves:** Multi-cloud cost benchmarking

**Expected insights:**
- AWS vs Azure vs GCP cost comparison
- Service-level cost differences
- Migration cost considerations
- Optimal cloud selection by workload

**Action items:**
- Identify workloads better suited for other clouds
- Negotiate better AWS pricing
- Implement multi-cloud strategy
- Optimize for each cloud's strengths

**Business impact:** Informed cloud strategy, potential 15-30% savings through optimization

---

### Use Case 103: Serverless vs Container Cost Analysis
**Business Context:** Deciding between serverless (Lambda) and containers (ECS/EKS)

**Prompt:**
```
Compare costs of running current workloads on Lambda vs ECS/EKS for the last month. Include compute, networking, and operational overhead. Calculate break-even points
```

**What it solves:** Optimal compute platform selection

**Expected insights:**
- Lambda vs container cost comparison
- Break-even request volumes
- Operational cost considerations
- Workload suitability

**Action items:**
- Use Lambda for variable, event-driven workloads
- Use containers for steady-state workloads
- Implement hybrid approach
- Optimize based on usage patterns

**Business impact:** 30-50% compute cost optimization through right platform selection

---

### Use Case 104: Licensing Cost Optimization (BYOL)
**Business Context:** Evaluating Bring Your Own License vs License Included

**Prompt:**
```
Compare costs of BYOL vs License Included for RDS, Windows EC2, and other licensed software for the last quarter. Calculate savings from BYOL and migration effort
```

**What it solves:** Software licensing cost optimization

**Expected insights:**
- BYOL vs License Included costs
- Potential savings from BYOL
- License mobility considerations
- Compliance requirements

**Action items:**
- Migrate to BYOL where beneficial
- Optimize license utilization
- Negotiate enterprise agreements
- Track license compliance

**Business impact:** 30-50% licensing cost reduction, typical savings $20K-$150K annually

---

### Use Case 105: Commitment Flexibility Analysis
**Business Context:** Balancing commitment savings vs flexibility needs

**Prompt:**
```
Analyze current Reserved Instance and Savings Plans commitments. Show utilization, flexibility constraints, and calculate optimal commitment level balancing savings vs flexibility
```

**What it solves:** Optimal commitment strategy

**Expected insights:**
- Current commitment utilization
- Flexibility constraints
- Over/under-committed resources
- Optimal commitment level

**Action items:**
- Adjust commitment levels
- Use Convertible RIs for flexibility
- Combine RIs and Savings Plans
- Regular commitment reviews

**Business impact:** Maximized savings while maintaining flexibility

---

### Use Case 106: Workload Scheduling Cost Optimization
**Business Context:** Batch workloads that could run during off-peak hours

**Prompt:**
```
Identify batch processing workloads and calculate savings from scheduling during off-peak hours using Spot instances or lower-cost time windows
```

**What it solves:** Time-based cost optimization

**Expected insights:**
- Batch workload costs
- Spot instance savings potential
- Scheduling flexibility
- Off-peak optimization opportunities

**Action items:**
- Schedule non-urgent workloads for off-peak
- Use Spot instances for batch processing
- Implement workload prioritization
- Optimize resource utilization

**Business impact:** 60-80% batch processing cost reduction

---

### Use Case 107: API Gateway Caching ROI
**Business Context:** Evaluating if API Gateway caching justifies the cost

**Prompt:**
```
Compare API Gateway costs with and without caching for the last month. Calculate cache hit rates, backend cost savings, and ROI of caching
```

**What it solves:** Caching cost-benefit analysis

**Expected insights:**
- Caching costs vs savings
- Cache hit rates
- Backend load reduction
- ROI calculation

**Action items:**
- Enable caching for frequently accessed endpoints
- Optimize cache TTL settings
- Monitor cache effectiveness
- Adjust cache size based on usage

**Business impact:** 40-70% reduction in backend costs for cacheable endpoints

---

### Use Case 108: Database Connection Pooling Cost Impact
**Business Context:** Evaluating RDS Proxy cost vs connection management benefits

**Prompt:**
```
Compare RDS costs with and without RDS Proxy for the last month. Analyze connection patterns, database CPU utilization, and calculate ROI of connection pooling
```

**What it solves:** Connection pooling cost-benefit analysis

**Expected insights:**
- RDS Proxy costs
- Database resource savings
- Connection efficiency improvements
- ROI calculation

**Action items:**
- Implement RDS Proxy for high-connection workloads
- Optimize connection pooling settings
- Right-size database instances
- Monitor connection patterns

**Business impact:** 20-40% database cost reduction through better resource utilization

---

### Use Case 109: Auto Scaling Effectiveness Analysis
**Business Context:** Verifying auto-scaling is actually saving money

**Prompt:**
```
Compare costs and resource utilization with auto-scaling enabled vs static capacity for the last quarter. Calculate actual savings achieved and identify optimization opportunities
```

**What it solves:** Auto-scaling ROI verification

**Expected insights:**
- Auto-scaling cost savings
- Scaling efficiency metrics
- Over/under-scaling patterns
- Configuration optimization

**Action items:**
- Optimize scaling policies
- Adjust scaling thresholds
- Implement predictive scaling
- Fine-tune cooldown periods

**Business impact:** 30-50% cost reduction through effective auto-scaling

---

### Use Case 110: Managed Service vs Self-Managed Cost Analysis
**Business Context:** Deciding between managed services and self-managed alternatives

**Prompt:**
```
Compare total cost of ownership for managed services (RDS, ElastiCache, OpenSearch) vs self-managed alternatives on EC2 for the last quarter. Include operational overhead
```

**What it solves:** Build vs buy decision for infrastructure

**Expected insights:**
- Managed service costs
- Self-managed infrastructure costs
- Operational overhead comparison
- Total cost of ownership

**Action items:**
- Use managed services for critical workloads
- Consider self-managed for cost-sensitive workloads
- Factor in operational complexity
- Optimize based on team capabilities

**Business impact:** Informed infrastructure decisions, potential 20-40% savings or better reliability

---

## Industry-Specific Optimization

### Use Case 111: E-Commerce Peak Season Cost Planning
**Business Context:** E-commerce business preparing for Black Friday/Cyber Monday

**Prompt:**
```
Analyze historical costs during previous peak seasons. Forecast costs for upcoming peak season with 5x traffic increase. Plan capacity and calculate optimal mix of on-demand, RIs, and Spot
```

**What it solves:** Peak season cost planning and optimization

**Expected insights:**
- Historical peak season costs
- Forecasted peak costs
- Optimal capacity mix
- Cost per order during peaks

**Action items:**
- Pre-purchase RIs for baseline capacity
- Plan Spot instances for peak capacity
- Implement aggressive auto-scaling
- Optimize for cost per transaction

**Business impact:** 40-60% peak season cost optimization, typical savings $50K-$500K per event

---

### Use Case 112: SaaS Multi-Tenant Cost Optimization
**Business Context:** SaaS platform with thousands of tenants

**Prompt:**
```
Analyze costs by tenant tier (free, starter, professional, enterprise) for the last quarter. Calculate cost per tenant, identify unprofitable tiers, and optimize resource allocation
```

**What it solves:** SaaS tenant cost optimization and profitability

**Expected insights:**
- Cost per tenant by tier
- Unprofitable customer segments
- Resource usage patterns
- Pricing optimization opportunities

**Action items:**
- Implement resource limits per tier
- Optimize for high-cost tenants
- Adjust pricing based on costs
- Identify upsell opportunities

**Business impact:** Improved SaaS unit economics, 25-40% cost reduction per tenant

---

### Use Case 113: Media Streaming Cost Optimization
**Business Context:** Video streaming platform with high bandwidth costs

**Prompt:**
```
Analyze media delivery costs for the last month including CloudFront, S3, MediaConvert, and data transfer. Calculate cost per viewer hour and identify optimization opportunities
```

**What it solves:** Media streaming cost efficiency

**Expected insights:**
- Cost per viewer hour
- Bandwidth cost breakdown
- Transcoding costs
- CDN efficiency

**Action items:**
- Optimize video encoding settings
- Implement adaptive bitrate efficiently
- Use CloudFront caching aggressively
- Consider reserved capacity for predictable traffic

**Business impact:** 40-60% media delivery cost reduction, typical savings $30K-$300K annually

---

### Use Case 114: Gaming Backend Cost Optimization
**Business Context:** Gaming platform with variable player counts

**Prompt:**
```
Analyze gaming backend costs for the last month including compute, DynamoDB, ElastiCache, and data transfer. Calculate cost per active user and optimize for player engagement patterns
```

**What it solves:** Gaming infrastructure cost efficiency

**Expected insights:**
- Cost per active user
- Peak vs off-peak costs
- Regional cost distribution
- Optimization opportunities

**Action items:**
- Use Spot instances for game servers
- Implement aggressive auto-scaling
- Optimize database access patterns
- Use regional pricing differences

**Business impact:** 50-70% infrastructure cost reduction, improved unit economics

---

### Use Case 115: Healthcare HIPAA Compliance Cost Analysis
**Business Context:** Healthcare application with HIPAA compliance requirements

**Prompt:**
```
Allocate costs of HIPAA compliance requirements (encryption, logging, BAA services) for the last quarter. Show compliance overhead and identify optimization opportunities while maintaining compliance
```

**What it solves:** HIPAA compliance cost optimization

**Expected insights:**
- Total compliance costs
- Compliance overhead percentage
- Required vs optional security measures
- Optimization opportunities

**Action items:**
- Optimize encryption key usage
- Right-size logging retention
- Consolidate compliance tools
- Automate compliance processes

**Business impact:** 20-35% compliance cost reduction while maintaining HIPAA requirements

---

### Use Case 116: Financial Services Regulatory Cost Management
**Business Context:** Financial services with strict regulatory requirements

**Prompt:**
```
Track costs of regulatory compliance resources (audit logging, data retention, security controls) for the last quarter. Show cost by regulation (SOX, PCI-DSS, etc.) and optimize
```

**What it solves:** Regulatory compliance cost visibility

**Expected insights:**
- Cost by regulatory requirement
- Compliance overhead
- Redundant controls
- Optimization opportunities

**Action items:**
- Consolidate overlapping controls
- Optimize data retention
- Automate compliance reporting
- Right-size security resources

**Business impact:** 25-40% regulatory cost reduction while maintaining compliance

---

### Use Case 117: IoT Device Fleet Cost Management
**Business Context:** IoT platform with millions of connected devices

**Prompt:**
```
Analyze IoT costs per device for the last month including connectivity, messaging, data storage, and processing. Calculate cost per device and identify optimization opportunities
```

**What it solves:** IoT fleet cost efficiency

**Expected insights:**
- Cost per device
- Message volume patterns
- Data storage growth
- Processing costs

**Action items:**
- Implement message batching
- Optimize data retention
- Use edge processing to reduce cloud costs
- Implement device-level cost limits

**Business impact:** 50-70% per-device cost reduction, critical for IoT profitability

---

### Use Case 118: Education Platform Cost Optimization
**Business Context:** EdTech platform with seasonal usage patterns (academic calendar)

**Prompt:**
```
Analyze costs across academic year showing peak (semester) vs off-peak (summer) periods. Forecast costs for next academic year and optimize for seasonal patterns
```

**What it solves:** Seasonal education platform cost optimization

**Expected insights:**
- Peak vs off-peak cost ratios
- Seasonal usage patterns
- Optimization opportunities
- Annual cost forecast

**Action items:**
- Scale down during off-peak periods
- Use Spot instances for peak capacity
- Implement aggressive auto-scaling
- Optimize storage for seasonal data

**Business impact:** 40-60% cost reduction through seasonal optimization

---

## Executive and Strategic Use Cases

### Use Case 119: Cloud Cost as Percentage of Revenue
**Business Context:** Board wants to understand cloud efficiency metrics

**Prompt:**
```
Calculate AWS costs as percentage of revenue for the last 4 quarters. Show trend, compare against industry benchmarks, and identify if cloud costs are scaling efficiently with business growth
```

**What it solves:** Strategic cloud cost efficiency metrics

**Expected insights:**
- Cloud cost as % of revenue trend
- Efficiency improvements or degradation
- Comparison to industry benchmarks
- Unit economics trends

**Action items:**
- Set target cloud cost percentage
- Implement cost optimization initiatives
- Align infrastructure with business growth
- Report to board regularly

**Business impact:** Strategic cost management, improved investor confidence

---

### Use Case 120: M&A Due Diligence Cost Analysis
**Business Context:** Acquiring company, need to assess their AWS infrastructure costs

**Prompt:**
```
Analyze target company's AWS costs for the last year. Identify waste, optimization opportunities, and calculate post-acquisition cost synergies and optimization potential
```

**What it solves:** M&A infrastructure cost assessment

**Expected insights:**
- Current cost baseline
- Waste and inefficiency
- Optimization potential
- Integration cost synergies

**Action items:**
- Factor optimization savings into valuation
- Plan post-acquisition optimization
- Identify consolidation opportunities
- Assess technical debt

**Business impact:** Informed M&A decisions, $100K-$1M+ optimization potential

---

### Use Case 121: IPO Readiness Cost Optimization
**Business Context:** Preparing for IPO, need to demonstrate cost efficiency

**Prompt:**
```
Analyze AWS cost trends, efficiency metrics, and optimization initiatives for the last 2 years. Prepare cost efficiency narrative for IPO prospectus showing improving unit economics
```

**What it solves:** IPO readiness cost story

**Expected insights:**
- Historical cost trends
- Efficiency improvements
- Unit economics trajectory
- Cost optimization maturity

**Action items:**
- Implement aggressive optimization
- Document efficiency improvements
- Establish cost governance
- Prepare investor materials

**Business impact:** Improved IPO valuation through demonstrated cost efficiency

---

### Use Case 122: Quarterly Business Review Cost Metrics
**Business Context:** CFO needs comprehensive cost metrics for QBR

**Prompt:**
```
Generate comprehensive quarterly cost report including total spend, YoY growth, cost per customer, cost per transaction, optimization savings achieved, and forecast for next quarter
```

**What it solves:** Executive-level cost reporting

**Expected insights:**
- Comprehensive cost metrics
- Trend analysis
- Optimization achievements
- Forward-looking forecast

**Action items:**
- Present to executive team
- Set quarterly cost targets
- Align on optimization priorities
- Track progress against goals

**Business impact:** Executive alignment on cost management strategy

---

### Use Case 123: Investor Relations Cost Efficiency Metrics
**Business Context:** Investors asking about cloud cost efficiency

**Prompt:**
```
Prepare investor-friendly cost efficiency metrics for the last year including cost per user, cost per transaction, gross margin impact, and efficiency improvements achieved
```

**What it solves:** Investor communication on cost efficiency

**Expected insights:**
- Investor-relevant cost metrics
- Efficiency improvement trends
- Gross margin impact
- Competitive positioning

**Action items:**
- Communicate efficiency story to investors
- Demonstrate cost discipline
- Show improving unit economics
- Build investor confidence

**Business impact:** Improved investor confidence, potential valuation impact

---

### Use Case 124: Board-Level Cloud Strategy Cost Analysis
**Business Context:** Board reviewing cloud strategy and associated costs

**Prompt:**
```
Analyze total cloud investment for the last year including infrastructure costs, optimization savings, and ROI. Compare against on-premises alternative and justify cloud strategy
```

**What it solves:** Strategic cloud investment justification

**Expected insights:**
- Total cloud investment
- Cloud vs on-premises comparison
- Optimization achievements
- Strategic value beyond cost

**Action items:**
- Present cloud strategy to board
- Justify cloud investment
- Show optimization discipline
- Align on future strategy

**Business impact:** Board alignment on cloud strategy and investment

---

### Use Case 125: Cost Optimization Program ROI
**Business Context:** Demonstrating value of cost optimization team/program

**Prompt:**
```
Calculate total savings achieved by cost optimization program for the last year. Show savings by initiative, team investment, and ROI of optimization efforts
```

**What it solves:** Cost optimization program value demonstration

**Expected insights:**
- Total savings achieved
- Savings by initiative
- Program investment vs savings
- ROI calculation

**Action items:**
- Demonstrate program value
- Justify continued investment
- Expand successful initiatives
- Share wins across organization

**Business impact:** Justified optimization program investment, typical 10:1 ROI

---

## Conclusion and Implementation Guide

### Prioritization Matrix for 100+ Use Cases

**Immediate Priority (Week 1-2):**
- Use Cases 1-8: Foundation and visibility
- Use Cases 17-21: Quick wins (idle resources, cleanup)
- Use Cases 31-36: Anomaly detection

**High Priority (Month 1-2):**
- Use Cases 9-16: Service-specific optimization
- Use Cases 25-30: Commitment-based savings
- Use Cases 51-60: Advanced service optimization

**Medium Priority (Month 3-6):**
- Use Cases 37-42: Multi-account management
- Use Cases 61-70: Container and database optimization
- Use Cases 94-100: Advanced cost allocation

**Strategic Priority (Ongoing):**
- Use Cases 43-47: Forecasting and planning
- Use Cases 119-125: Executive and strategic metrics
- Industry-specific use cases (111-118)

### Success Metrics Dashboard

Track these KPIs monthly:

**Financial Metrics:**
1. Total AWS Spend (monthly trend)
2. Cost Savings Achieved (vs baseline)
3. Cost Avoidance (prevented increases)
4. Cost per Customer/User
5. Cloud Cost as % of Revenue

**Efficiency Metrics:**
6. RI/SP Coverage %
7. RI/SP Utilization %
8. Idle Resource %
9. Tagging Compliance %
10. Right-Sizing Adoption %

**Operational Metrics:**
11. Budget Variance %
12. Forecast Accuracy %
13. Anomaly Detection Rate
14. Time to Resolve Anomalies
15. Optimization Initiatives Completed

### Team Structure for Cost Optimization

**FinOps Team (Recommended):**
- FinOps Lead (1)
- Cloud Cost Analysts (2-3)
- Engineering Liaisons (embedded in teams)
- Executive Sponsor (CFO or CTO)

**Responsibilities:**
- Daily cost monitoring
- Weekly anomaly reviews
- Monthly optimization initiatives
- Quarterly strategic planning
- Continuous education and enablement

### Automation Recommendations

**Must-Have Automations:**
1. Daily cost anomaly alerts
2. Weekly cost reports by team
3. Monthly optimization recommendations
4. Quarterly forecast updates
5. Real-time budget alerts

**Advanced Automations:**
6. Auto-shutdown of idle resources
7. Auto-scaling based on cost targets
8. Automated RI/SP purchases
9. Automated tagging enforcement
10. Cost-aware CI/CD pipelines

### Cost Optimization Culture

**Developer Enablement:**
- Cost visibility in development tools
- Cost impact in code reviews
- Cost optimization training
- Cost-aware architecture reviews

**Team Accountability:**
- Team-level cost budgets
- Monthly cost reviews
- Cost optimization OKRs
- Recognition for savings

**Executive Engagement:**
- Monthly cost reviews
- Quarterly optimization roadmap
- Annual cost efficiency targets
- Board-level cost metrics

---

## Final Recommendations

### For Small Teams (<50 people):
**Focus on:** Use Cases 1-30 (foundation, quick wins, commitments)
**Expected Savings:** 30-50% in Year 1
**Time Investment:** 4-8 hours/week

### For Medium Teams (50-200 people):
**Focus on:** Use Cases 1-70 (add service-specific and advanced optimization)
**Expected Savings:** 40-60% in Year 1
**Time Investment:** 1-2 FTE dedicated to cost optimization

### For Large Teams (200+ people):
**Focus on:** All 125 use cases with dedicated FinOps team
**Expected Savings:** 50-70% in Year 1
**Time Investment:** 3-5 FTE FinOps team

### Universal Best Practices:
1. Start with visibility (tagging, cost allocation)
2. Capture quick wins (idle resources, cleanup)
3. Implement commitments (RIs, Savings Plans)
4. Build automation (alerts, policies, auto-scaling)
5. Foster culture (accountability, education, recognition)
6. Continuous improvement (monthly reviews, optimization)

---

**Remember:** Cost optimization is a journey, not a destination. These 125 use cases provide a comprehensive framework, but the key is consistent execution, team accountability, and continuous improvement. Start with high-impact use cases, demonstrate value quickly, and build momentum for long-term cost efficiency.

**Ready to start? Begin with Use Case 1 and work through the prioritization matrix systematically. The savings compound quickly, and the cost-aware culture you build will deliver value for years to come.**

---

## Quick Reference: Use Cases by Savings Potential

**Highest Savings Potential (>$100K annually):**
- Use Case 9: EC2 Right-Sizing
- Use Case 25: Reserved Instance Coverage
- Use Case 26: Savings Plans
- Use Case 59: EMR Cluster Optimization
- Use Case 69: OpenSearch Optimization
- Use Case 92: Disaster Recovery Optimization
- Use Case 101: Graviton Migration

**Medium Savings Potential ($20K-$100K annually):**
- Use Case 10: RDS Optimization
- Use Case 11: S3 Storage Class Optimization
- Use Case 13: Data Transfer Optimization
- Use Case 22: CloudFront Optimization
- Use Case 60: SageMaker Training Optimization
- Use Case 61: EKS Cluster Optimization

**Quick Wins (<$20K but immediate):**
- Use Case 17: Idle Resource Identification
- Use Case 19: Elastic IP Cleanup
- Use Case 21: Snapshot Cleanup
- Use Case 63: ECR Image Cleanup
- Use Case 100: Shadow IT Discovery

Use this reference to prioritize based on your organization's size and cost profile!
