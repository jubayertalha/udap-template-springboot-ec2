# __UDAP_PROJECT__

Production-ready Spring Boot API on AWS EC2.

Built from a UDAP Marketplace production blueprint — infrastructure (Terraform),
configuration (Ansible/CI) and the deployment pipeline are inherited; the
application code in this repository is yours to evolve.

**Stack:** Java 17 / Spring Boot · Maven · nginx · Ubuntu 22.04 EC2 · Terraform · Ansible

- `GET /health` — health probe used by the deploy pipeline's verify stage
- `GET /` — landing page (replace it with your application)
