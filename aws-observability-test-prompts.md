
A complete guide to testing all features of the AWS Observability Power with Kiro CLI. Each prompt includes context, expected outcomes, and practical use cases.

---

## Table of Contents
1. [CloudWatch Logs (Prompts 1-12)](#cloudwatch-logs)
2. [CloudWatch Metrics & Alarms (Prompts 13-20)](#cloudwatch-metrics--alarms)
3. [Application Signals - APM (Prompts 21-30)](#application-signals---apm)
4. [CloudTrail Security Auditing (Prompts 31-38)](#cloudtrail-security-auditing)
5. [Codebase Observability Analysis (Prompts 39-44)](#codebase-observability-analysis)
6. [AWS Documentation Access (Prompts 45-47)](#aws-documentation-access)
7. [Integrated Workflows (Prompts 48-50)](#integrated-workflows)

---

## CloudWatch Logs

### Prompt 1: List All Log Groups
**Prompt:**
```
Show me all my CloudWatch log groups
```

**What it tests:** Basic log group discovery and metadata retrieval

**Expected outcome:** List of all log groups with names, creation dates, retention settings, and storage sizes

**Use case:** Initial exploration of logging infrastructure, identifying which services are logging to CloudWatch

**Blog value:** Demonstrates the starting point for log analysis - understanding what logs are available

---

### Prompt 2: Basic Error Search
**Prompt:**
```
Search for all ERROR level logs in /aws/lambda/my-function from the last 2 hours
```

**What it tests:** Basic log querying with filters and time ranges

**Expected outcome:** Filtered list of error logs with timestamps, messages, and log streams

**Use case:** Quick error detection in a specific service

**Blog value:** Shows simple but powerful log filtering capabilities

---

### Prompt 3: JSON Field Extraction
**Prompt:**
```
Query /aws/lambda/checkout-service logs and extract userId, orderId, and amount from JSON messages where amount > 1000 in the last 24 hours
```

**What it tests:** CloudWatch Logs Insights parse command for structured data extraction

**Expected outcome:** Parsed JSON fields displayed in tabular format with filtering applied

**Use case:** Analyzing structured logs for business metrics and high-value transactions

**Blog value:** Demonstrates advanced log parsing for structured data analysis

---

### Prompt 4: Performance Aggregation
**Prompt:**
```
Calculate average, p95, and p99 response times by endpoint from /aws/lambda/api-gateway logs for the last 6 hours
```

**What it tests:** Statistical aggregations and percentile calculations

**Expected outcome:** Table showing endpoints with average, p95, and p99 latency metrics

**Use case:** Performance analysis and identifying slow endpoints

**Blog value:** Shows how to derive performance metrics from logs

---

### Prompt 5: Error Rate Over Time
**Prompt:**
```
Show me the error rate over time in 5-minute intervals for /aws/ecs/my-service from the last 4 hours
```

**What it tests:** Time-series aggregation with bin() function

**Expected outcome:** Time-series data showing error percentage in 5-minute buckets

**Use case:** Identifying when errors started occurring and their frequency

**Blog value:** Demonstrates temporal analysis for incident investigation

---

### Prompt 6: Multi-Log-Group Query
**Prompt:**
```
Search for "timeout" errors across all Lambda function log groups in the last hour
```

**What it tests:** Querying multiple log groups simultaneously

**Expected outcome:** Consolidated results from multiple Lambda log groups showing timeout errors

**Use case:** Cross-service error investigation

**Blog value:** Shows how to search across distributed systems

---

### Prompt 7: Pattern Detection
**Prompt:**
```
Analyze /aws/lambda/payment-processor for common log patterns and anomalies in the last 24 hours
```

**What it tests:** Automated pattern detection using analyze_log_group

**Expected outcome:** Identified log patterns, frequencies, and detected anomalies

**Use case:** Discovering unexpected log patterns or unusual behavior

**Blog value:** Demonstrates AI-powered log analysis capabilities

---

### Prompt 8: User Activity Tracking
**Prompt:**
```
Find all actions performed by userId "user-12345" in application logs from the last 7 days
```

**What it tests:** User-specific log filtering and activity tracking

**Expected outcome:** Chronological list of all actions by specific user

**Use case:** User behavior analysis, debugging user-reported issues

**Blog value:** Shows how to track individual user journeys through logs

---

### Prompt 9: Exception Stack Trace Search
**Prompt:**
```
Find all NullPointerException stack traces in /aws/ecs/java-service logs from yesterday
```

**What it tests:** Searching for specific exception types and stack traces

**Expected outcome:** Complete stack traces for NullPointerException errors

**Use case:** Debugging specific error types in production

**Blog value:** Demonstrates exception tracking and debugging workflows

---

### Prompt 10: Request Volume Analysis
**Prompt:**
```
Count requests per minute grouped by HTTP status code for /aws/apigateway/my-api in the last 3 hours
```

**What it tests:** Aggregation by multiple dimensions with time binning

**Expected outcome:** Time-series showing request counts by status code (200, 400, 500, etc.)

**Use case:** Understanding traffic patterns and error distribution

**Blog value:** Shows traffic analysis and health monitoring

---

### Prompt 11: Correlation ID Tracking
**Prompt:**
```
Trace all log entries with correlationId "abc-123-xyz" across all services from the last 12 hours
```

**What it tests:** Distributed tracing through correlation IDs in logs

**Expected outcome:** Complete request flow across multiple services

**Use case:** End-to-end request tracing in microservices

**Blog value:** Demonstrates distributed system debugging

---

### Prompt 12: Top Error Messages
**Prompt:**
```
Show me the top 10 most frequent error messages in /aws/lambda/order-service from the last 24 hours
```

**What it tests:** Aggregation and ranking of error messages

**Expected outcome:** Ranked list of error messages with occurrence counts

**Use case:** Identifying the most impactful errors to fix first

**Blog value:** Shows prioritization approach for error resolution

---

## CloudWatch Metrics & Alarms

### Prompt 13: Lambda Function Metrics
**Prompt:**
```
Show me Invocations, Errors, Duration, and Throttles metrics for Lambda function my-checkout-function for the last 24 hours
```

**What it tests:** Multi-metric retrieval for a specific resource

**Expected outcome:** Time-series data for all requested Lambda metrics

**Use case:** Comprehensive Lambda function health check

**Blog value:** Demonstrates complete function monitoring

---

### Prompt 14: EC2 CPU Utilization
**Prompt:**
```
Get average CPU utilization for EC2 instance i-1234567890abcdef0 for the last 7 days with 1-hour granularity
```

**What it tests:** Long-term metric trends with custom periods

**Expected outcome:** Week-long CPU utilization trend data

**Use case:** Capacity planning and performance baseline establishment

**Blog value:** Shows historical analysis for optimization

---

### Prompt 15: RDS Database Performance
**Prompt:**
```
Analyze DatabaseConnections, CPUUtilization, and ReadLatency for RDS instance my-postgres-db from the last 6 hours
```

**What it tests:** Database-specific metrics monitoring

**Expected outcome:** Database performance metrics showing connections, CPU, and latency

**Use case:** Database performance troubleshooting

**Blog value:** Demonstrates database monitoring patterns

---

### Prompt 16: Metrics Insights Query
**Prompt:**
```
Use Metrics Insights to find all Lambda functions with error rate > 5% in the last hour
```

**What it tests:** Advanced metric filtering and aggregation with Metrics Insights

**Expected outcome:** List of Lambda functions exceeding error threshold

**Use case:** Proactive error detection across all functions

**Blog value:** Shows advanced querying capabilities

---

### Prompt 17: Alarm Recommendations
**Prompt:**
```
Give me recommended alarm configurations for Lambda function my-payment-processor
```

**What it tests:** Intelligent alarm recommendation based on AWS best practices

**Expected outcome:** Suggested alarm thresholds for errors, duration, throttles with rationale

**Use case:** Setting up monitoring for new services

**Blog value:** Demonstrates AI-powered alarm configuration

---

### Prompt 18: Active Alarms Review
**Prompt:**
```
Show me all alarms currently in ALARM state
```

**What it tests:** Real-time alarm status monitoring

**Expected outcome:** List of active alarms with details on what triggered them

**Use case:** Incident detection and triage

**Blog value:** Shows real-time monitoring dashboard

---

### Prompt 19: Alarm History Analysis
**Prompt:**
```
Show alarm history for HighCPUAlarm for the last 30 days
```

**What it tests:** Historical alarm state changes and patterns

**Expected outcome:** Timeline of alarm state transitions with timestamps

**Use case:** Understanding alarm frequency and false positive rates

**Blog value:** Demonstrates alarm tuning workflow

---

### Prompt 20: Custom Metric Analysis
**Prompt:**
```
Show me the custom metric OrdersProcessed in namespace MyApp/Orders with Sum statistic for the last 24 hours
```

**What it tests:** Custom CloudWatch metrics retrieval

**Expected outcome:** Business metric data showing order processing volume

**Use case:** Business metrics monitoring and reporting

**Blog value:** Shows integration of business metrics with technical monitoring

---

## Application Signals - APM

### Prompt 21: List All Services
**Prompt:**
```
Show me all services monitored by Application Signals
```

**What it tests:** Service discovery and inventory

**Expected outcome:** List of all instrumented services with metadata

**Use case:** Understanding microservices landscape

**Blog value:** Demonstrates service catalog capabilities

---

### Prompt 22: Service Health Overview
**Prompt:**
```
Get health metrics for service checkout-service including latency, error rate, and request volume
```

**What it tests:** Service-level observability metrics

**Expected outcome:** P50/P90/P95/P99 latency, error rate, and throughput metrics

**Use case:** Service health dashboard

**Blog value:** Shows comprehensive service monitoring

---

### Prompt 23: Service Dependencies
**Prompt:**
```
Show me the service map and dependencies for payment-service
```

**What it tests:** Service dependency visualization and call paths

**Expected outcome:** Upstream and downstream service dependencies with call volumes

**Use case:** Understanding service architecture and blast radius

**Blog value:** Demonstrates dependency mapping

---

### Prompt 24: SLO Compliance Check
**Prompt:**
```
Check SLO compliance for order-service and show error budget status
```

**What it tests:** Service Level Objective monitoring

**Expected outcome:** SLO compliance percentage, error budget remaining, and breach status

**Use case:** SLO tracking and reliability engineering

**Blog value:** Shows SRE best practices implementation

---

### Prompt 25: High Latency Investigation
**Prompt:**
```
Find all traces for checkout-service where latency > 2 seconds in the last hour
```

**What it tests:** Trace filtering by performance criteria

**Expected outcome:** Slow traces with detailed span information

**Use case:** Performance troubleshooting and optimization

**Blog value:** Demonstrates performance debugging workflow

---

### Prompt 26: Error Trace Analysis
**Prompt:**
```
Show me all failed traces for payment-service with 5xx errors from the last 30 minutes
```

**What it tests:** Error-specific trace retrieval

**Expected outcome:** Failed traces with error details and stack traces

**Use case:** Error root cause analysis

**Blog value:** Shows error investigation process

---

### Prompt 27: Service Operation Metrics
**Prompt:**
```
Analyze performance of the POST /checkout operation in checkout-service for the last 6 hours
```

**What it tests:** Operation-level (endpoint-level) metrics

**Expected outcome:** Latency percentiles, error rate, and volume for specific operation

**Use case:** API endpoint performance monitoring

**Blog value:** Demonstrates granular operation monitoring

---

### Prompt 28: Audit Services
**Prompt:**
```
Run a comprehensive audit of all services using Application Signals with SLO and operation metric analysis
```

**What it tests:** Primary audit tool for service health assessment

**Expected outcome:** Detailed audit report covering SLO compliance, operation metrics, and recommendations

**Use case:** Regular health checks and proactive monitoring

**Blog value:** Shows automated service auditing capabilities

---

### Prompt 29: Trace Search with Filters
**Prompt:**
```
Search transaction spans for user-service where userId = "user-789" and status = "error" in the last 24 hours
```

**What it tests:** 100% trace visibility via OpenTelemetry span querying

**Expected outcome:** All matching spans (not just X-Ray's 5% sample) with full context

**Use case:** Complete request tracing for specific users or conditions

**Blog value:** Demonstrates comprehensive trace search beyond sampling

---

### Prompt 30: Canary Failure Analysis
**Prompt:**
```
Analyze failures for CloudWatch Synthetics canary my-api-canary from the last 7 days
```

**What it tests:** Synthetic monitoring integration and failure root cause analysis

**Expected outcome:** Canary failure patterns, screenshots, HAR files, and correlated service metrics

**Use case:** Proactive monitoring and user experience validation

**Blog value:** Shows synthetic monitoring integration

---

## CloudTrail Security Auditing

### Prompt 31: Recent IAM Changes
**Prompt:**
```
Show me all IAM policy changes in the last 24 hours
```

**What it tests:** Security-critical event tracking

**Expected outcome:** IAM policy modifications with who made changes and when

**Use case:** Security auditing and compliance

**Blog value:** Demonstrates security monitoring

---

### Prompt 32: Resource Deletion Tracking
**Prompt:**
```
Find all S3 bucket deletions in the last 30 days
```

**What it tests:** Resource lifecycle tracking

**Expected outcome:** Deleted S3 buckets with deletion timestamps and user identities

**Use case:** Audit trail for resource changes

**Blog value:** Shows accountability and change tracking

---

### Prompt 33: User Activity Audit
**Prompt:**
```
Show all API calls made by IAM user john.doe in the last 7 days
```

**What it tests:** User-specific activity tracking

**Expected outcome:** Complete API call history for specific user

**Use case:** User behavior analysis and security investigation

**Blog value:** Demonstrates user activity monitoring

---

### Prompt 34: Failed Authentication Attempts
**Prompt:**
```
Find all failed console login attempts in the last 48 hours
```

**What it tests:** Security incident detection

**Expected outcome:** Failed login events with source IPs and usernames

**Use case:** Detecting unauthorized access attempts

**Blog value:** Shows security threat detection

---

### Prompt 35: EC2 Instance Changes
**Prompt:**
```
Track all EC2 instance launches and terminations in us-east-1 from the last week
```

**What it tests:** Infrastructure change tracking

**Expected outcome:** EC2 lifecycle events with instance IDs and initiators

**Use case:** Infrastructure audit and cost tracking

**Blog value:** Demonstrates infrastructure governance

---

### Prompt 36: Security Group Modifications
**Prompt:**
```
Show all security group rule changes in the last 30 days
```

**What it tests:** Network security change tracking

**Expected outcome:** Security group modifications with before/after states

**Use case:** Network security auditing

**Blog value:** Shows network security monitoring

---

### Prompt 37: Cross-Account Activity
**Prompt:**
```
Find all AssumeRole events from external accounts in the last 24 hours
```

**What it tests:** Cross-account access monitoring

**Expected outcome:** Role assumption events with source account IDs

**Use case:** Multi-account security monitoring

**Blog value:** Demonstrates cross-account governance

---

### Prompt 38: Compliance Report Generation
**Prompt:**
```
Generate a compliance report showing all administrative actions (IAM, EC2, S3, RDS changes) in the last 90 days
```

**What it tests:** Comprehensive audit reporting

**Expected outcome:** Detailed compliance report with all administrative changes

**Use case:** Regulatory compliance and audit preparation

**Blog value:** Shows compliance automation

---

## Codebase Observability Analysis

### Prompt 39: Python Application Audit
**Prompt:**
```
Analyze my Python Flask application in ./src for observability gaps including logging, metrics, and tracing
```

**What it tests:** Multi-language codebase analysis for Python

**Expected outcome:** Detailed report on logging patterns, missing instrumentation, error handling gaps

**Use case:** Improving observability before production deployment

**Blog value:** Demonstrates automated code analysis

---

### Prompt 40: Java Microservice Assessment
**Prompt:**
```
Audit the Java Spring Boot service in ./payment-service for distributed tracing coverage and metrics instrumentation
```

**What it tests:** Java-specific observability patterns

**Expected outcome:** Analysis of X-Ray integration, custom metrics, and trace context propagation

**Use case:** Microservices observability validation

**Blog value:** Shows framework-specific analysis

---

### Prompt 41: Node.js API Logging Review
**Prompt:**
```
Review logging patterns in my Node.js Express API in ./api and identify silent failures
```

**What it tests:** Logging gap identification in JavaScript/TypeScript

**Expected outcome:** Missing log statements, empty catch blocks, and unhandled promise rejections

**Use case:** Improving debuggability of Node.js applications

**Blog value:** Demonstrates logging best practices enforcement

---

### Prompt 42: Go Service Health Checks
**Prompt:**
```
Analyze my Go service in ./cmd for health check endpoints and readiness probes
```

**What it tests:** Health check and operational readiness assessment

**Expected outcome:** Evaluation of /health and /ready endpoints with recommendations

**Use case:** Kubernetes deployment readiness

**Blog value:** Shows operational best practices

---

### Prompt 43: Error Handling Analysis
**Prompt:**
```
Audit error handling patterns across my entire codebase in ./src and identify areas with poor error visibility
```

**What it tests:** Cross-cutting error handling review

**Expected outcome:** Prioritized list of error handling gaps with code examples

**Use case:** Improving production debugging capabilities

**Blog value:** Demonstrates comprehensive error handling review

---

### Prompt 44: Observability Baseline Report
**Prompt:**
```
Generate a complete observability baseline report for my application including logging, metrics, tracing, and actionable recommendations
```

**What it tests:** Comprehensive observability assessment

**Expected outcome:** Full report with severity-prioritized gaps and implementation guidance

**Use case:** Establishing observability standards for new services

**Blog value:** Shows end-to-end observability maturity assessment

---

## AWS Documentation Access

### Prompt 45: CloudWatch Logs Insights Syntax
**Prompt:**
```
Search AWS documentation for CloudWatch Logs Insights query syntax and examples
```

**What it tests:** Documentation search capabilities

**Expected outcome:** Relevant documentation pages with query syntax reference

**Use case:** Learning CloudWatch Logs Insights query language

**Blog value:** Shows integrated documentation access

---

### Prompt 46: X-Ray SDK Integration Guide
**Prompt:**
```
Find AWS documentation on integrating X-Ray SDK with Lambda functions in Python
```

**What it tests:** Service-specific documentation retrieval

**Expected outcome:** Step-by-step integration guides and code examples

**Use case:** Implementing distributed tracing

**Blog value:** Demonstrates contextual help

---

### Prompt 47: Application Signals Best Practices
**Prompt:**
```
Get AWS documentation recommendations for Application Signals setup and best practices
```

**What it tests:** Best practices documentation access

**Expected outcome:** Official AWS guidance on Application Signals implementation

**Use case:** Following AWS recommended patterns

**Blog value:** Shows access to authoritative guidance

---

## Integrated Workflows

### Prompt 48: Complete Incident Investigation
**Prompt:**
```
Investigate the production incident: checkout-service is showing high error rates. 
1. Check Application Signals for service health and SLO breaches
2. Query logs for error patterns in the last hour
3. Review CloudTrail for recent deployments or configuration changes
4. Analyze traces for failed requests
5. Provide root cause analysis and recommendations
```

**What it tests:** Multi-tool incident response workflow

**Expected outcome:** Comprehensive incident analysis using logs, metrics, traces, and audit data

**Use case:** Real-world production incident response

**Blog value:** Demonstrates complete observability platform integration

---

### Prompt 49: Performance Optimization Workflow
**Prompt:**
```
Help me optimize payment-service performance:
1. Analyze Application Signals for P95/P99 latency trends
2. Find slow operations in logs with duration > 1000ms
3. Examine traces to identify bottlenecks
4. Check CloudWatch metrics for resource utilization
5. Recommend optimizations with supporting data
```

**What it tests:** Performance analysis across multiple data sources

**Expected outcome:** Data-driven performance optimization recommendations

**Use case:** Systematic performance improvement

**Blog value:** Shows performance engineering workflow

---

### Prompt 50: Security Incident Response
**Prompt:**
```
Investigate potential security incident:
1. Check CloudTrail for unusual IAM activity in the last 24 hours
2. Query application logs for authentication failures
3. Review Application Signals for unusual traffic patterns
4. Identify affected services and data access
5. Generate security incident report with timeline and recommendations
```

**What it tests:** Security-focused multi-tool investigation

**Expected outcome:** Complete security incident analysis with timeline and impact assessment

**Use case:** Security incident response and forensics

**Blog value:** Demonstrates security monitoring and response capabilities

---

## Testing Tips for Your Blog

### Setup Recommendations
1. **Use a test AWS account** with sample applications deployed
2. **Generate test data** using load testing tools (e.g., Apache JMeter, Locust)
3. **Create intentional errors** to demonstrate error tracking
4. **Deploy sample microservices** to showcase Application Signals
5. **Enable CloudTrail** in all regions for comprehensive auditing

### Blog Structure Suggestions
1. **Introduction**: Overview of AWS Observability Power capabilities
2. **Setup Guide**: Step-by-step configuration with screenshots
3. **Feature Deep-Dives**: Group prompts by feature area (as organized above)
4. **Real-World Scenarios**: Use prompts 48-50 as case studies
5. **Best Practices**: Tips learned from testing
6. **Troubleshooting**: Common issues and solutions
7. **Conclusion**: Summary and next steps

### Screenshot Opportunities
- Log query results with highlighted insights
- Service dependency maps from Application Signals
- Alarm configuration recommendations
- CloudTrail security audit findings
- Codebase observability gap reports
- Integrated incident investigation workflow

### Code Examples to Include
- Sample CloudWatch Logs Insights queries
- Python/Java instrumentation code snippets
- Alarm configuration JSON
- SLO definition examples
- CloudTrail event filtering patterns

### Value Propositions to Highlight
1. **Unified observability**: Single interface for logs, metrics, traces, and security
2. **AI-powered insights**: Automated pattern detection and recommendations
3. **Developer productivity**: Natural language queries instead of complex syntax
4. **Comprehensive coverage**: From code analysis to production monitoring
5. **Security integration**: Observability + security in one platform
6. **Cost efficiency**: Optimized queries and intelligent data source selection

---

## Additional Testing Scenarios

### Edge Cases to Test
- Empty result sets (no logs in time range)
- Very large result sets (pagination handling)
- Invalid log group names (error handling)
- Cross-region queries (multi-region support)
- Rate limiting scenarios (API throttling)
- Malformed query syntax (error messages)

### Performance Testing
- Query response times for different time ranges
- Multi-log-group query performance
- Large aggregation query handling
- Concurrent query execution

### Integration Testing
- Correlation between logs and traces
- Metric-to-log correlation
- CloudTrail event to application log correlation
- End-to-end request tracing across services

---

## Conclusion

These 50 prompts provide comprehensive coverage of the AWS Observability Power's capabilities. They're designed to:

1. **Test every major feature** across all integrated services
2. **Demonstrate real-world use cases** that readers can relate to
3. **Show progressive complexity** from basic to advanced scenarios
4. **Highlight integration points** between different observability tools
5. **Provide actionable examples** that readers can adapt to their needs

Use these prompts as a foundation for your blog post, adding your own insights, screenshots, and lessons learned. The combination of technical depth and practical examples will provide significant value to your readers.

Good luck with your blog post! 🚀


---

# 50 Additional Real-World Business Use Cases

These prompts focus on practical, day-to-day scenarios that engineering teams, DevOps, SREs, and business stakeholders encounter in production environments.

---

## Business Operations & Customer Experience

### Use Case 51: Customer Transaction Failure Investigation
**Business Context:** Customer support received complaints about failed payment transactions

**Prompt:**
```
Find all failed payment transactions in the last 2 hours where statusCode = 500 or error contains "payment_failed". Extract customerId, orderId, amount, and error message from /aws/lambda/payment-gateway logs
```

**Why it matters:** Direct revenue impact - every failed transaction is lost revenue

**Expected insights:**
- Number of affected customers
- Common failure patterns
- Specific error messages causing failures
- Time when failures started

**Business impact:** Faster resolution = recovered revenue, improved customer satisfaction

---

### Use Case 52: Black Friday Traffic Surge Monitoring
**Business Context:** E-commerce site preparing for Black Friday, need real-time traffic monitoring

**Prompt:**
```
Show me real-time request volume, error rate, and P95 latency for checkout-service and payment-service. Alert me if error rate exceeds 1% or P95 latency exceeds 500ms
```

**Why it matters:** Peak shopping events can make or break annual revenue targets

**Expected insights:**
- Current system capacity vs demand
- Services approaching limits
- Early warning signs of degradation

**Business impact:** Proactive scaling prevents outages during critical revenue periods

---

### Use Case 53: Mobile App Crash Investigation
**Business Context:** App store reviews mention crashes during checkout on iOS app

**Prompt:**
```
Search for crash reports and exceptions in /aws/lambda/mobile-api logs where userAgent contains "iOS" and endpoint = "/checkout" from the last 7 days. Group by iOS version and error type
```

**Why it matters:** App crashes directly impact conversion rates and app store ratings

**Expected insights:**
- Specific iOS versions affected
- Crash frequency and patterns
- Correlation with specific app features

**Business impact:** Targeted fixes improve conversion rates by 5-15%

---

### Use Case 54: API Rate Limiting Impact Analysis
**Business Context:** Product team wants to understand if rate limiting is affecting legitimate users

**Prompt:**
```
Find all 429 (Too Many Requests) responses in API Gateway logs from the last 24 hours. Extract clientId, endpoint, and request count. Identify top 10 clients hitting rate limits
```

**Why it matters:** Overly aggressive rate limiting loses customers; too lenient enables abuse

**Expected insights:**
- Legitimate users vs potential abusers
- Endpoints most frequently rate-limited
- Optimal rate limit thresholds

**Business impact:** Balanced rate limiting protects infrastructure while maintaining user experience

---

### Use Case 55: Third-Party API Dependency Monitoring
**Business Context:** Payment processor (Stripe/PayPal) integration showing intermittent issues

**Prompt:**
```
Analyze all outbound API calls to payment-processor.com from payment-service. Show success rate, average response time, and timeout errors for the last 6 hours
```

**Why it matters:** Third-party dependencies are single points of failure for critical business functions

**Expected insights:**
- Third-party API reliability metrics
- Timeout patterns indicating their issues
- Impact on your service SLOs

**Business impact:** Data for vendor SLA discussions, justification for fallback strategies

---

### Use Case 56: Geographic Performance Analysis
**Business Context:** International expansion - need to understand performance by region

**Prompt:**
```
Query CloudFront logs and extract response times grouped by edge location. Show P95 latency for users in EU, APAC, and US regions accessing /api/products endpoint
```

**Why it matters:** Poor performance in new markets kills expansion efforts

**Expected insights:**
- Regional performance disparities
- Need for additional edge locations
- Database replication requirements

**Business impact:** Informed infrastructure decisions for global expansion

---

### Use Case 57: Subscription Renewal Failure Tracking
**Business Context:** SaaS business noticing drop in renewal success rate

**Prompt:**
```
Find all subscription renewal attempts in the last 30 days from /aws/lambda/billing-service. Calculate success rate by payment method (credit_card, paypal, bank_transfer) and identify failure reasons
```

**Why it matters:** Failed renewals = immediate churn and revenue loss

**Expected insights:**
- Payment methods with highest failure rates
- Common failure reasons (expired cards, insufficient funds)
- Timing patterns (end of month, specific days)

**Business impact:** Targeted retry strategies can recover 20-30% of failed renewals

---

### Use Case 58: Feature Adoption Tracking
**Business Context:** Product team launched new feature, needs usage metrics

**Prompt:**
```
Track usage of the new "quick-checkout" feature by counting requests to /api/quick-checkout endpoint. Show daily active users, conversion rate vs standard checkout, and error rate from the last 14 days
```

**Why it matters:** Data-driven product decisions require accurate usage metrics

**Expected insights:**
- Feature adoption rate
- Comparative performance vs existing features
- Technical issues blocking adoption

**Business impact:** Validates product investments, guides iteration priorities

---

## DevOps & Site Reliability Engineering

### Use Case 59: Deployment Impact Analysis
**Business Context:** Just deployed new version, need to verify no regressions

**Prompt:**
```
Compare error rates, latency (P50, P95, P99), and throughput for order-service between 2 hours before deployment (14:00-16:00) and 2 hours after deployment (16:00-18:00). Highlight any metrics that degraded by more than 10%
```

**Why it matters:** Catch deployment issues before they impact all users

**Expected insights:**
- Performance regressions introduced
- New error patterns
- Capacity changes

**Business impact:** Fast rollback decisions prevent widespread customer impact

---

### Use Case 60: Database Connection Pool Exhaustion
**Business Context:** Application intermittently can't connect to database

**Prompt:**
```
Query application logs for "connection pool exhausted" or "too many connections" errors. Correlate with RDS DatabaseConnections metric to identify when connection limits are reached
```

**Why it matters:** Connection pool issues cause cascading failures across services

**Expected insights:**
- Peak connection usage times
- Services not releasing connections
- Optimal pool size configuration

**Business impact:** Prevents service outages, optimizes resource utilization

---

### Use Case 61: Memory Leak Detection
**Business Context:** Lambda functions showing increasing duration over time

**Prompt:**
```
Analyze Lambda function memory usage and duration metrics for user-service over the last 7 days. Show trend of average duration and identify if it's increasing over time, suggesting a memory leak
```

**Why it matters:** Memory leaks increase costs and eventually cause failures

**Expected insights:**
- Functions with growing memory usage
- Correlation with specific code paths
- Optimal memory allocation

**Business impact:** Prevents outages, reduces Lambda costs by 20-40%

---

### Use Case 62: Auto-Scaling Effectiveness Review
**Business Context:** EC2 auto-scaling group not scaling as expected

**Prompt:**
```
Show EC2 CPU utilization, request count, and auto-scaling events for the last 24 hours. Identify periods where CPU exceeded 80% but no scale-out occurred, or CPU was below 20% but no scale-in occurred
```

**Why it matters:** Ineffective auto-scaling causes performance issues or wasted costs

**Expected insights:**
- Auto-scaling policy effectiveness
- Scaling lag times
- Optimal threshold configurations

**Business impact:** Right-sized infrastructure saves 30-50% on compute costs

---

### Use Case 63: Cold Start Impact on User Experience
**Business Context:** Lambda cold starts causing poor user experience

**Prompt:**
```
Identify Lambda cold starts in the last 24 hours by filtering for init_duration > 0. Calculate percentage of cold starts vs warm starts, and compare P95 latency between cold and warm invocations for customer-facing functions
```

**Why it matters:** Cold starts can add 1-5 seconds to response times

**Expected insights:**
- Cold start frequency and impact
- Functions most affected
- Justification for provisioned concurrency

**Business impact:** Improved user experience, data-driven optimization decisions

---

### Use Case 64: Microservices Cascade Failure Detection
**Business Context:** One service failure causing downstream impacts

**Prompt:**
```
Analyze service dependencies in Application Signals. When auth-service shows errors, trace the impact to downstream services (user-service, order-service, payment-service). Show error propagation timeline
```

**Why it matters:** Understanding blast radius is critical for incident response

**Expected insights:**
- Service dependency chains
- Failure propagation patterns
- Services lacking proper circuit breakers

**Business impact:** Faster incident resolution, architectural improvements

---

### Use Case 65: Container Restart Loop Investigation
**Business Context:** ECS tasks restarting repeatedly, causing service instability

**Prompt:**
```
Query ECS container logs for the last hour before each restart. Look for OOMKilled events, application crashes, or health check failures. Correlate with ECS task state change events from CloudTrail
```

**Why it matters:** Restart loops waste resources and degrade service availability

**Expected insights:**
- Root cause of restarts (OOM, crashes, health checks)
- Memory/CPU resource requirements
- Application initialization issues

**Business impact:** Stable services, optimized resource allocation

---

### Use Case 66: API Gateway Throttling Analysis
**Business Context:** Customers reporting intermittent API access issues

**Prompt:**
```
Analyze API Gateway metrics for the last 24 hours. Show count of throttled requests (4xx errors with ThrottleReason), identify which API keys or IP addresses are being throttled, and compare against configured limits
```

**Why it matters:** Throttling legitimate traffic loses customers; not throttling enables abuse

**Expected insights:**
- Throttling frequency and patterns
- Legitimate users vs abusers
- Optimal throttle configurations

**Business impact:** Balanced protection and user experience

---

## Security & Compliance

### Use Case 67: Data Exfiltration Detection
**Business Context:** Security team needs to monitor for unusual data access patterns

**Prompt:**
```
Find all S3 GetObject API calls from CloudTrail in the last 24 hours where more than 1000 objects were accessed by a single user or role. Flag any access from unusual IP addresses or outside business hours
```

**Why it matters:** Early detection of data breaches minimizes damage

**Expected insights:**
- Unusual data access patterns
- Compromised credentials
- Insider threat indicators

**Business impact:** Prevents data breaches, maintains compliance, protects reputation

---

### Use Case 68: Privilege Escalation Monitoring
**Business Context:** Compliance requires monitoring for unauthorized privilege changes

**Prompt:**
```
Track all IAM policy attachments, role assumption, and permission boundary changes in the last 7 days. Highlight any user who gained admin privileges or assumed roles they don't normally use
```

**Why it matters:** Privilege escalation is a common attack vector

**Expected insights:**
- Unauthorized permission changes
- Anomalous role assumptions
- Compliance violations

**Business impact:** Prevents security breaches, maintains audit compliance

---

### Use Case 69: PCI-DSS Compliance Audit
**Business Context:** Annual PCI-DSS audit requires proof of access controls

**Prompt:**
```
Generate a report of all access to payment-related resources (RDS databases tagged Environment=payment, S3 buckets with "payment" in name) in the last 90 days. Show who accessed what, when, and from where
```

**Why it matters:** PCI-DSS non-compliance can result in fines and loss of payment processing ability

**Expected insights:**
- Complete access audit trail
- Unauthorized access attempts
- Compliance gaps

**Business impact:** Passes audits, maintains payment processing capability

---

### Use Case 70: Encryption Key Usage Audit
**Business Context:** Security policy requires all data encrypted, need to verify

**Prompt:**
```
Query CloudTrail for all KMS key usage in the last 30 days. Identify any S3 buckets, RDS instances, or EBS volumes created without encryption, and any decrypt operations from unusual sources
```

**Why it matters:** Unencrypted data violates security policies and regulations

**Expected insights:**
- Resources lacking encryption
- Unusual decryption patterns
- Key usage anomalies

**Business impact:** Maintains security posture, regulatory compliance

---

### Use Case 71: Suspicious Login Pattern Detection
**Business Context:** Need to detect compromised accounts through login anomalies

**Prompt:**
```
Analyze console login events from CloudTrail. Flag any logins from new geographic locations, multiple failed attempts followed by success, or logins outside normal business hours for each user
```

**Why it matters:** Compromised accounts are entry points for attacks

**Expected insights:**
- Anomalous login patterns
- Potentially compromised accounts
- Geographic anomalies

**Business impact:** Early detection prevents account takeovers

---

### Use Case 72: GDPR Data Access Request
**Business Context:** Customer exercised GDPR right to know what data you have

**Prompt:**
```
Find all log entries containing userId "user-12345" across all services in the last 12 months. Extract what data was accessed, processed, or stored about this user
```

**Why it matters:** GDPR compliance is legally required, violations result in massive fines

**Expected insights:**
- Complete user data inventory
- Data processing activities
- Data retention compliance

**Business impact:** GDPR compliance, avoids fines up to 4% of revenue

---

### Use Case 73: Insider Threat Investigation
**Business Context:** Employee being terminated, need to audit their recent activities

**Prompt:**
```
Show all AWS API calls made by IAM user "john.smith" in the last 30 days. Highlight any data downloads, permission changes, resource deletions, or access to sensitive resources
```

**Why it matters:** Departing employees may attempt data theft or sabotage

**Expected insights:**
- Complete activity timeline
- Suspicious actions
- Data accessed or downloaded

**Business impact:** Prevents data theft, enables legal action if needed

---

## Cost Optimization Through Observability

### Use Case 74: Unused Resource Identification
**Business Context:** Need to reduce AWS costs by finding unused resources

**Prompt:**
```
Find all Lambda functions with zero invocations in the last 30 days. Also identify ECS services with zero active tasks and RDS instances with zero connections for extended periods
```

**Why it matters:** Unused resources waste money without providing value

**Expected insights:**
- Completely unused resources
- Candidates for deletion
- Potential cost savings

**Business impact:** Immediate cost reduction of 10-20% by removing waste

---

### Use Case 75: Over-Provisioned Lambda Functions
**Business Context:** Lambda costs are high, suspect over-provisioning

**Prompt:**
```
Analyze all Lambda functions and compare configured memory vs actual max memory used. Identify functions where max memory used is less than 60% of configured memory
```

**Why it matters:** Lambda pricing is based on configured memory, not used memory

**Expected insights:**
- Over-provisioned functions
- Optimal memory configurations
- Cost reduction opportunities

**Business impact:** 20-40% reduction in Lambda costs through right-sizing

---

### Use Case 76: High-Cost Error Investigation
**Business Context:** Errors causing expensive retry loops

**Prompt:**
```
Find all Lambda functions with error rates above 10% in the last 24 hours. Calculate the cost of failed invocations (errors still incur charges) and identify the most expensive failing functions
```

**Why it matters:** Failed invocations cost money without delivering value

**Expected insights:**
- Most expensive errors
- Retry loop costs
- ROI of fixing specific errors

**Business impact:** Fixing high-cost errors provides immediate ROI

---

### Use Case 77: Data Transfer Cost Analysis
**Business Context:** Data transfer costs unexpectedly high

**Prompt:**
```
Analyze CloudFront and VPC Flow Logs to identify services with high data transfer volumes. Show data transfer between availability zones, regions, and to the internet. Identify optimization opportunities
```

**Why it matters:** Data transfer can be 10-30% of AWS bill

**Expected insights:**
- Cross-AZ traffic that could be optimized
- Services sending excessive data
- Architecture changes to reduce transfer

**Business impact:** 20-50% reduction in data transfer costs

---

## Development & Testing

### Use Case 78: Test Environment Cost Waste
**Business Context:** Development and staging environments running 24/7 unnecessarily

**Prompt:**
```
Show resource utilization (CPU, requests, connections) for all resources tagged Environment=dev or Environment=staging during nights (8pm-8am) and weekends. Identify resources with near-zero utilization that could be shut down
```

**Why it matters:** Non-production environments often waste 40-60% of cloud spend

**Expected insights:**
- Resources running idle
- Shutdown schedule opportunities
- Cost savings potential

**Business impact:** 50-70% cost reduction on non-production environments

---

### Use Case 79: Load Test Results Analysis
**Business Context:** Just completed load test, need to analyze results

**Prompt:**
```
Analyze metrics during load test window (2pm-3pm today) for all services. Show peak throughput achieved, error rates at different load levels, P95/P99 latency trends, and identify bottlenecks
```

**Why it matters:** Load tests validate capacity planning and identify limits

**Expected insights:**
- Maximum sustainable load
- Breaking points and bottlenecks
- Services needing optimization

**Business impact:** Confident capacity planning, prevents production outages

---

### Use Case 80: Canary Deployment Validation
**Business Context:** Deployed new version to 10% of traffic, need to validate before full rollout

**Prompt:**
```
Compare metrics between canary deployment (version v2.1) and stable deployment (version v2.0) for the last hour. Show error rate, latency, and throughput differences. Flag if canary shows >5% degradation in any metric
```

**Why it matters:** Canary deployments catch issues before they impact all users

**Expected insights:**
- Canary vs stable performance comparison
- Regressions in new version
- Go/no-go decision data

**Business impact:** Prevents bad deployments from reaching production

---

### Use Case 81: Integration Test Failure Investigation
**Business Context:** CI/CD pipeline integration tests failing intermittently

**Prompt:**
```
Query logs from test environment during failed test runs. Look for timeout errors, connection failures, or external dependency issues. Correlate with test execution timestamps from CI/CD logs
```

**Why it matters:** Flaky tests slow down development and hide real issues

**Expected insights:**
- Root causes of test failures
- Environmental issues vs code issues
- Test reliability improvements needed

**Business impact:** Faster development cycles, more reliable deployments

---

### Use Case 82: API Contract Validation
**Business Context:** Need to ensure API changes don't break existing clients

**Prompt:**
```
Analyze API Gateway logs for the last 7 days. Identify all unique request/response schemas used by clients. Compare against new API version to detect breaking changes
```

**Why it matters:** Breaking API changes cause client application failures

**Expected insights:**
- Active API usage patterns
- Deprecated endpoints still in use
- Breaking change impact assessment

**Business impact:** Prevents breaking changes, maintains client trust

---

## Team Productivity & Collaboration

### Use Case 83: On-Call Engineer Handoff Report
**Business Context:** On-call shift ending, need to brief next engineer

**Prompt:**
```
Generate an on-call summary for the last 24 hours: all alarms triggered, incidents investigated, deployments made, and current system health status across all services
```

**Why it matters:** Smooth handoffs prevent missed issues and duplicate work

**Expected insights:**
- Recent incidents and resolutions
- Current system state
- Ongoing issues requiring attention

**Business impact:** Improved on-call efficiency, better incident response

---

### Use Case 84: Sprint Retrospective Metrics
**Business Context:** Team retrospective needs data on production issues during sprint

**Prompt:**
```
For the last 2 weeks, show: number of production incidents, mean time to resolution, services with most errors, and deployment frequency. Compare against previous sprint
```

**Why it matters:** Data-driven retrospectives lead to meaningful improvements

**Expected insights:**
- Sprint quality metrics
- Improvement trends
- Problem areas needing focus

**Business impact:** Continuous improvement, higher quality releases

---

### Use Case 85: New Team Member Onboarding
**Business Context:** New engineer joining team, needs to understand system behavior

**Prompt:**
```
Generate a system overview report: all services in production, their dependencies, typical traffic patterns, common errors, and recent incidents. Include links to relevant dashboards and runbooks
```

**Why it matters:** Faster onboarding means productive team members sooner

**Expected insights:**
- System architecture and behavior
- Common issues and solutions
- Key metrics to monitor

**Business impact:** Reduced onboarding time from weeks to days

---

### Use Case 86: Quarterly Business Review Metrics
**Business Context:** Engineering leadership needs metrics for QBR presentation

**Prompt:**
```
Generate Q4 2025 summary: system uptime percentage, number of incidents by severity, mean time to resolution trends, deployment frequency, and year-over-year improvements
```

**Why it matters:** Executive visibility into engineering effectiveness and reliability

**Expected insights:**
- Quarterly reliability metrics
- Improvement trends
- Areas needing investment

**Business impact:** Justified engineering investments, demonstrated value

---

## Advanced Troubleshooting

### Use Case 87: Intermittent Network Issue Investigation
**Business Context:** Users reporting occasional timeouts, but can't reproduce consistently

**Prompt:**
```
Find all timeout errors (duration > 30000ms or error contains "timeout") across all services in the last 7 days. Group by hour of day and day of week to identify patterns. Correlate with network metrics
```

**Why it matters:** Intermittent issues are hardest to diagnose but impact user trust

**Expected insights:**
- Temporal patterns in timeouts
- Affected services and endpoints
- Network vs application issues

**Business impact:** Resolves elusive issues, improves reliability

---

### Use Case 88: Database Deadlock Analysis
**Business Context:** Application occasionally fails with database deadlock errors

**Prompt:**
```
Search RDS logs and application logs for deadlock errors in the last 30 days. Extract the queries involved, frequency of deadlocks, and timing patterns. Identify which transactions are conflicting
```

**Why it matters:** Deadlocks cause transaction failures and poor user experience

**Expected insights:**
- Queries causing deadlocks
- Frequency and patterns
- Transaction isolation issues

**Business impact:** Optimized queries, reduced failures

---

### Use Case 89: DNS Resolution Failure Tracking
**Business Context:** Intermittent service communication failures suspected to be DNS-related

**Prompt:**
```
Search for DNS resolution errors, "unknown host", or "name resolution failed" across all service logs. Correlate with Route53 query logs to identify DNS lookup failures
```

**Why it matters:** DNS issues cause cascading failures across microservices

**Expected insights:**
- DNS resolution failure patterns
- Affected service communications
- DNS configuration issues

**Business impact:** Improved service reliability, faster communication

---

### Use Case 90: Message Queue Backlog Investigation
**Business Context:** SQS queue depth growing, messages not being processed

**Prompt:**
```
Show SQS queue metrics (ApproximateNumberOfMessagesVisible, ApproximateAgeOfOldestMessage) for the last 6 hours. Correlate with consumer Lambda function metrics (invocations, errors, throttles) to identify processing bottleneck
```

**Why it matters:** Queue backlogs delay business-critical processing

**Expected insights:**
- Queue growth rate
- Consumer processing capacity
- Bottleneck identification

**Business impact:** Restored processing, prevented data loss

---

### Use Case 91: WebSocket Connection Stability
**Business Context:** Real-time features using WebSockets showing connection drops

**Prompt:**
```
Analyze API Gateway WebSocket connection metrics: connection count, message count, connection errors, and integration errors. Identify patterns in connection drops (time of day, duration, error types)
```

**Why it matters:** WebSocket stability critical for real-time user experience

**Expected insights:**
- Connection stability metrics
- Drop patterns and causes
- Infrastructure scaling needs

**Business impact:** Improved real-time feature reliability

---

### Use Case 92: GraphQL Query Performance Analysis
**Business Context:** GraphQL API showing variable performance, need to identify expensive queries

**Prompt:**
```
Parse GraphQL query logs to extract query complexity, execution time, and resolver performance. Identify the top 10 slowest queries and most frequently executed queries
```

**Why it matters:** Expensive GraphQL queries can overwhelm backend services

**Expected insights:**
- Most expensive queries
- Query optimization opportunities
- Caching candidates

**Business impact:** 50-80% improvement in API performance

---

### Use Case 93: CDN Cache Hit Rate Optimization
**Business Context:** CloudFront costs high, suspect poor cache hit rates

**Prompt:**
```
Analyze CloudFront access logs for the last 7 days. Calculate cache hit rate by content type and URL pattern. Identify frequently requested content with low cache hit rates
```

**Why it matters:** Poor cache hit rates increase origin load and costs

**Expected insights:**
- Cache hit rates by content type
- Cacheable content not being cached
- Cache configuration improvements

**Business impact:** 30-50% reduction in origin load and costs

---

### Use Case 94: Serverless Cold Start Optimization
**Business Context:** Step Functions workflow showing inconsistent execution times

**Prompt:**
```
Analyze Step Functions execution history and Lambda function metrics within the workflow. Identify which Lambda functions have high cold start rates and their impact on overall workflow duration
```

**Why it matters:** Cold starts in workflows cause unpredictable execution times

**Expected insights:**
- Functions causing workflow delays
- Cold start frequency and impact
- Provisioned concurrency candidates

**Business impact:** Predictable workflow performance, better SLAs

---

### Use Case 95: Multi-Region Failover Validation
**Business Context:** Need to verify multi-region failover works as designed

**Prompt:**
```
Simulate primary region failure by analyzing Route53 health check logs and failover events. Track traffic shift to secondary region, error rates during failover, and recovery time
```

**Why it matters:** Failover must work correctly during actual disasters

**Expected insights:**
- Failover timing and effectiveness
- Issues during region switch
- Recovery time objectives (RTO)

**Business impact:** Confidence in disaster recovery, validated business continuity

---

### Use Case 96: API Versioning Impact Analysis
**Business Context:** Deprecating old API version, need to understand impact

**Prompt:**
```
Analyze API Gateway logs to identify all clients still using deprecated API version v1. Show request volume by client, endpoints used, and migration timeline needed
```

**Why it matters:** Premature deprecation breaks client applications

**Expected insights:**
- Active users of deprecated API
- Migration effort required
- Safe deprecation timeline

**Business impact:** Smooth API evolution, maintained client relationships

---

### Use Case 97: Batch Job Failure Pattern Analysis
**Business Context:** Nightly batch jobs failing intermittently

**Prompt:**
```
Analyze batch job logs (ECS tasks, Batch jobs, or scheduled Lambdas) for the last 30 days. Identify failure patterns: time of day, data volume correlation, resource constraints, or external dependency issues
```

**Why it matters:** Batch job failures delay business operations and reporting

**Expected insights:**
- Failure root causes
- Resource sizing issues
- Dependency reliability

**Business impact:** Reliable batch processing, timely business operations

---

### Use Case 98: Mobile App Backend Performance by Version
**Business Context:** Different mobile app versions showing different performance characteristics

**Prompt:**
```
Parse API logs to extract mobile app version from User-Agent header. Compare error rates, API call patterns, and latency across app versions. Identify if specific versions have issues
```

**Why it matters:** App version-specific issues require targeted fixes

**Expected insights:**
- Performance by app version
- Version-specific bugs
- Adoption rates of new versions

**Business impact:** Targeted bug fixes, informed deprecation decisions

---

### Use Case 99: Compliance Log Retention Verification
**Business Context:** Audit requires proof of log retention policies

**Prompt:**
```
List all CloudWatch log groups and their retention settings. Identify any log groups with retention less than required 90 days for compliance, or infinite retention causing unnecessary costs
```

**Why it matters:** Compliance violations risk fines; excessive retention wastes money

**Expected insights:**
- Non-compliant log retention
- Cost optimization opportunities
- Governance gaps

**Business impact:** Compliance adherence, optimized storage costs

---

### Use Case 100: End-to-End Transaction Tracing
**Business Context:** Customer reported issue with specific order, need complete transaction history

**Prompt:**
```
Trace order ID "ORD-123456" across all services: API Gateway → Lambda → SQS → Processing → Database → Notification. Show complete timeline with latency at each hop, any errors, and final outcome
```

**Why it matters:** Customer issues require complete transaction visibility

**Expected insights:**
- Complete transaction flow
- Where delays or failures occurred
- Root cause of customer issue

**Business impact:** Faster customer issue resolution, improved satisfaction

---

## Implementation Guide for These Use Cases

### Prioritization Framework

**Tier 1 - Immediate Value (Implement First):**
- Use Cases 51-58: Direct revenue and customer impact
- Use Cases 59-66: Operational stability
- Use Cases 67-73: Security and compliance

**Tier 2 - Efficiency Gains:**
- Use Cases 74-77: Cost optimization
- Use Cases 83-86: Team productivity
- Use Cases 87-94: Advanced troubleshooting

**Tier 3 - Maturity & Scale:**
- Use Cases 78-82: Development practices
- Use Cases 95-100: Advanced scenarios

### Success Metrics

Track these KPIs to measure observability ROI:

1. **Mean Time to Detection (MTTD)**: How quickly you identify issues
2. **Mean Time to Resolution (MTTR)**: How quickly you fix issues
3. **False Positive Rate**: Alarm accuracy
4. **Cost Savings**: From optimization use cases
5. **Deployment Frequency**: Enabled by confidence in observability
6. **Customer Satisfaction**: Improved through faster issue resolution

### Team Adoption Strategy

**Week 1-2: Foundation**
- Implement Use Cases 1, 2, 13, 18, 21 (basic monitoring)
- Train team on Kiro CLI basics
- Establish baseline metrics

**Week 3-4: Incident Response**
- Implement Use Cases 48, 51, 59, 87 (incident workflows)
- Create runbooks using these prompts
- Practice incident response drills

**Week 5-6: Proactive Monitoring**
- Implement Use Cases 52, 60, 61, 74 (proactive detection)
- Set up automated alerts
- Establish SLOs

**Week 7-8: Optimization**
- Implement Use Cases 74-77 (cost optimization)
- Implement Use Cases 92-94 (performance optimization)
- Measure and report savings

**Ongoing: Continuous Improvement**
- Add use cases based on team needs
- Refine prompts based on learnings
- Share knowledge across teams

---

## Conclusion

These 100 total use cases (50 original + 50 additional) provide comprehensive coverage of real-world observability scenarios. They're organized by business impact and designed to:

1. **Solve actual problems** teams face daily
2. **Demonstrate clear ROI** through revenue protection, cost savings, and efficiency
3. **Scale with maturity** from basic monitoring to advanced optimization
4. **Enable data-driven decisions** across engineering, product, and business teams
5. **Improve customer experience** through faster issue resolution and proactive monitoring

The key to success is starting with high-impact use cases (Tier 1), demonstrating value quickly, and building team confidence in observability-driven operations. Each use case includes the business context to help you prioritize based on your organization's specific needs.

Remember: Observability is not just about collecting data—it's about asking the right questions at the right time to drive business outcomes. These prompts give you a head start on asking those questions.
