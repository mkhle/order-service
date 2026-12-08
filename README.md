# order-service

Orders API

Created from the **idp-lab Python golden path**. Owner: `group:default/payments-team`.

- Push to `main` and GitHub Actions tests, builds, pushes to ECR and deploys to EKS (`dev` namespace).
- Endpoints: `/`, `/healthz`, `/metrics` (scraped by Prometheus automatically).
- Change replicas or resources in `deploy/values.yaml`. Platform quotas still apply.
