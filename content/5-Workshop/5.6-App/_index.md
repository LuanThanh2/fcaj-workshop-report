---
title: "Deploy Retail Store"
date: 2026-12-20T00:00:00+07:00
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

### Step 1. Identify the services to deploy

Open a terminal in `05_RetailStore_k8s_manifests_with_Data_Plane`. In the editor, open the `02_RetailStore_Microservices` subfolder. The first four folders contain the application services. The last folder holds UI, the storefront shoppers see.

![Four internal services and the UI folder in stage 05](../../../static/images/5-Workshop/retail-store/guide-apps.png)

In 03_ingress, open `01_ingress_http_ip_mode.yaml`. Check the internet-facing scheme, ip target type and HTTP 80 listener. Restrict `inbound-cidrs` to approved client IPs. The value `0.0.0.0/0` allows all IPv4 addresses.

{{< lab-commands "dryrun" "Validate the manifests" >}}

Confirm the target cluster is retail-dev-eksdemo1 and look for server dry run. Apply only the folders listed in this guide. The five extra Pods in `04_Verification_Pods` would exceed the capacity available during this lab.

### Step 2. Start the internal services

First, we configure secret retrieval so Catalog and Orders can sign in to their databases. We then start both services along with Carts.

{{< lab-commands "backendpods" "Create the SecretProviderClasses and start Catalog, Carts and Orders" >}}

Wait for all three to report successfully rolled out. Check for the `catalog-db` and `orders-db` secrets and start Checkout so it can forward purchases to Orders.

{{< lab-commands "checkout" "Check secret names and start Checkout" >}}

### Step 3. Deploy the storefront

Open 05_ui → 02_ui_configmap.yaml. The four internal addresses point to Catalog, Carts, Checkout and Orders. UI calls those addresses for the data shoppers see.

{{< lab-commands "ui" "Start UI and inspect all five services" >}}

In K9s, select the default namespace and enter `:deploy`. Compare READY with the recorded check below. Each 1/1 means the service has its requested replica ready.

![Recorded verification output with a ready Pod for each of the five Deployments](../../../static/images/5-Workshop/retail-store/guide-ready.png)

### Step 4. Make the store accessible in a browser

UI is currently reachable inside the cluster. When we create an Ingress, the AWS Load Balancer Controller provisions an Application Load Balancer and registers the UI Pod IP. The ALB incurs charges.

![The browser contacts port 80 on the ALB, which forwards traffic to the UI Pod IP on port 8080](../../../static/images/5-Workshop/retail-store/guide-ingress.svg)

{{< lab-commands "ingress" "Create the Ingress and watch the ADDRESS column" >}}

Open **EC2 → Load Balancers** and select retail-store-http-ip-mode. Under Details, check that the type is Application and the status is Active.

![The Retail Store Application Load Balancer is Active](../../../static/images/5-Workshop/retail-store/guide-alb-status.png)

How does a request reach the storefront? Open **Listeners and rules**. In the HTTP:80 row, follow the link under Forward to target group. In this deployment, the group name starts with `k8s-default-ui-`.

![The HTTP listener on port 80 forwards requests to the UI target group](../../../static/images/5-Workshop/retail-store/guide-alb-listener.png)

On the target group page, open **Targets** and scroll to Registered targets. We can see one UI Pod IP address, port 8080 and a Healthy status.

![The registered UI target passes health checks on port 8080](../../../static/images/5-Workshop/retail-store/guide-alb-ui-target.png)

The browser contacts the ALB on port 80. The ALB forwards the request to port 8080 on the Pod. Pod IPs can change after a redeployment, so check the port and health status in the current deployment.

Once the Ingress ADDRESS appears, get the URL for this deployment and open it in a browser.

{{< lab-commands "url" "Retrieve the store URL and check for HTTP 200" >}}

### Step 5. Check the UI connections

Scroll to the bottom of the home page. Under Tools, select **Topology**.

![The Topology link in the footer](../../../static/images/5-Workshop/retail-store/guide-tools.png)

Under Application Services, look for four HEALTHY labels.

![Catalog and Carts are HEALTHY](../../../static/images/5-Workshop/retail-store/guide-catalog-cart.png) ![Checkout and Orders are HEALTHY](../../../static/images/5-Workshop/retail-store/guide-checkout-orders.png)

If the address is missing, inspect Ingress **Events** and controller logs. If the target is not Healthy, check port 8080 and `/actuator/health/readiness`.

With all four services ready, we can [place a test order](../5.7-Verify/_index.md).
