---
title: "Stage 05 · Deploying to EKS"
date: 2026-12-20T00:00:00+07:00
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

### Validate the manifests

Each Deployment requests one replica and uses an existing `1.3.0` image from Amazon ECR Public. No local application build is required.

Inspect `03_ingress/01_ingress_http_ip_mode.yaml`. The recorded demo uses public HTTP with `0.0.0.0/0`. Restrict the inbound CIDR to approved lab clients before rebuilding. Use synthetic inputs only. Stop on a context mismatch.

```bash
cd "$APP" || exit 1
m=02_RetailStore_Microservices
kubectl config current-context
kubectl -n default apply --dry-run=server -R \
  -f 01_secretproviderclass/ -f "$m/" -f 03_ingress/
```

Server dry-run checks the requests without persisting objects. For a missing SecretProviderClass CRD, revisit c16. Replace stale endpoints before continuing.

### Deploy in dependency order

```bash
kubectl -n default apply -f 01_secretproviderclass/
kubectl -n default apply -f "$m/01_catalog/05_catalog_mysql_externalname_service.yaml"
kubectl -n default apply -f "$m/01_catalog/" -f "$m/02_cart/" -f "$m/04_orders/" -f "$m/03_checkout/"
kubectl -n default rollout status deploy/catalog deploy/carts deploy/orders deploy/checkout --timeout=240s
kubectl -n default apply -f "$m/05_ui/"
kubectl -n default rollout status deploy/ui --timeout=180s
kubectl -n default get pods,svc
kubectl -n default get secret catalog-db orders-db -o name
```

Review each command before proceeding. Check Events for unavailable Deployments. For FailedMount inspect the association, ServiceAccount, permissions and volume. Changes to environment variables sourced from ConfigMaps require replacement Pods. A full cluster may need spare capacity for rollout.

### Expose the storefront

This step can provision a billable ALB.

```bash
kubectl -n default apply -f 03_ingress/
kubectl -n default get ingress retail-store-http-ip-mode
kubectl -n default describe ingress retail-store-http-ip-mode
```

Wait for a real hostname in ADDRESS. Open EC2 → Load Balancers, find the named ALB and inspect Target Groups. Check the IP target type, port 8080 and Healthy status. The health path is `/actuator/health/readiness`. For a missing ALB check Events, controller logs and public subnet tags. Ignore example hostnames containing xxxx.

[Kubectl apply](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_apply/) · [ALB](https://docs.aws.amazon.com/eks/latest/userguide/alb-ingress.html)
