---
title: "Week 6 Worklog"
date: 2026-11-02
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

**From Retail Store source code to a running container** · 02/11/2026 – 08/11/2026

### Week 6 objectives

- Understand how an application is packaged and how Kubernetes retrieves its image.
- Identify which settings can change when the same image runs in a different environment.

### Work completed this week

| Day | Task | Start date | End date | References |
| :--: | :-- | :--: | :--: | :-- |
| Mon | **Container lifecycle**<br>Distinguish a Dockerfile, the image built from it and the running process. Identify the application startup command. | 02/11/2026 | 02/11/2026 | [Docker](https://docs.docker.com/get-started/docker-overview/) |
| Tue | **Image references**<br>Break an Amazon ECR Public image reference into its registry, repository and tag. Locate the version used by a deployment. | 03/11/2026 | 03/11/2026 | [Amazon ECR Public](https://docs.aws.amazon.com/AmazonECR/latest/public/what-is-ecr.html)<br>[Container images](https://kubernetes.io/docs/concepts/containers/images/) |
| Wed | **Retail Store components**<br>Trace a purchase from the UI through Catalog and Carts to Checkout and Orders. Identify the browser-facing service. | 04/11/2026 | 04/11/2026 | [Retail Store](https://github.com/aws-containers/retail-store-sample-app) |
| Thu | **Environment variables**<br>Examine how the UI obtains backend URLs. Compare the sample data mode with calls to services in the cluster. | 05/11/2026 | 05/11/2026 | [ConfigMap](https://kubernetes.io/docs/concepts/configuration/configmap/)<br>[Retail Store](https://github.com/aws-containers/retail-store-sample-app) |
| Fri | **Readiness**<br>Compare process startup with the first point at which an application can serve requests. Identify an appropriate health path for each service. | 06/11/2026 | 06/11/2026 | [Readiness probes](https://kubernetes.io/docs/concepts/configuration/liveness-readiness-startup-probes/) |

### Week 6 outcomes

- I chose the published ECR Public images for the lab and used the source code to check variable names, ports and application behavior.
- I could trace a UI issue from an endpoint setting to the service responsible for that request.
