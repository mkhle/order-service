# order-service

Orders API

Created from the **idp-lab Python golden path**. Owner: `group:default/payments-team`.

- Push to `main`: GitHub Actions tests, builds and pushes to ECR, then Argo CD deploys to EKS (`dev` namespace).
- Endpoints: `/`, `/healthz`, `/metrics` (scraped by Prometheus automatically).
- Change replicas or resources in `deploy/values.yaml`. Platform quotas still apply.
