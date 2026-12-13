**Reusable CI/CD Pipeline Templates**

This directory contains the proposed GitLab CI/CD pipeline configurations for standardizing application delivery across 40 application teams.
The pipeline templates are centrally managed by the platform team, while individual application teams maintain their application source code and application-specific configurations.

**Pipeline Templates**
| File | Purpose |
|---|---|
| `.gitlab-ci.yml` | Example application-level pipeline configuration |
| `common.yml` | Common pipeline stages and controls |
| `ecs.yml` | Amazon ECS application deployment |
| `eks.yml` | Amazon EKS application deployment |
| `lambda.yml` | AWS Lambda application deployment |
| `terraform.yml` | AWS infrastructure provisioning |



**Implementation Status**

The pipeline configurations are illustrative examples of the proposed CI/CD platform. They have not been executed or validated in a live GitLab or AWS environment.
