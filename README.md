# Resilient Blue/Green Deployment Strategy

## Project Overview

This document designs a resilient Blue/Green deployment strategy for a User Authentication Service running on AWS ECS Fargate.

## Architecture Diagram

```mermaid
flowchart LR
    User[Users] --> DNS[Route 53 DNS]
    DNS --> ALB[Application Load Balancer]

    ALB --> TGBlue[Blue Target Group]
    ALB --> TGGreen[Green Target Group]

    TGBlue --> BlueService[ECS Fargate Blue Service v1]
    TGGreen --> GreenService[ECS Fargate Green Service v2]

    BlueService --> DB[(Amazon RDS PostgreSQL)]
    GreenService --> DB

    BlueService --> CW[CloudWatch]
    GreenService --> CW

    CW --> Alarm[CloudWatch Alarms]
    Alarm --> Rollback[Automatic Rollback]
```

## Infrastructure Setup

- Amazon ECS Fargate
- Application Load Balancer
- Blue Target Group
- Green Target Group
- Amazon RDS PostgreSQL
- CloudWatch Monitoring
- CodeDeploy Blue/Green Deployment

## Deployment Procedure

1. Build and push Docker image.
2. Create new ECS task definition.
3. Deploy Green environment.
4. Run smoke tests.
5. Verify health endpoint.
6. Shift 10% traffic.
7. Monitor metrics.
8. Shift 50% traffic.
9. Shift 100% traffic.
10. Retain Blue during bake period.

## Rollback Procedure

1. Detect deployment failure.
2. Stop traffic shift.
3. Route 100% traffic to Blue.
4. Verify Blue health.
5. Disable Green environment.
6. Investigate logs and redeploy later.

## Monitoring Metrics

- HTTP 5xx Error Rate
- Login Success Rate
- P95 Latency
- CPU Usage
- Memory Usage
- ECS Task Health
- Database Connection Errors
- ALB Target Health

## Database Migration Considerations

- Use backward-compatible migrations.
- Avoid destructive schema changes.
- Expand -> Deploy -> Validate -> Shift -> Contract.
- Keep Blue and Green compatible with the same database.

## Conclusion

This Blue/Green deployment strategy minimizes downtime, supports safe releases, enables rapid rollback, and improves deployment reliability.
