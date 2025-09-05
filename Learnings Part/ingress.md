# 📘 Ingress Controller in Kubernetes

## 🔹 What is an Ingress?

In Kubernetes, **Ingress** is an API object that manages external access to services within a cluster.
It acts like a **smart router** for HTTP/HTTPS traffic, defining rules for routing requests to different services based on:

* Hostname (`example.com`)
* Path (`/app1`, `/app2`)
* Protocol (HTTP/HTTPS with TLS termination)

👉 Without Ingress, we would expose services using **NodePort** or **LoadBalancer**, but that becomes difficult to manage at scale.
Ingress solves this problem by providing a centralized entry point.

---

## 🔹 What is an Ingress Controller?

The **Ingress Controller** is the **actual implementation** that listens to the Kubernetes API for Ingress resources and configures a load balancer or reverse proxy accordingly.

Think of it like this:

* **Ingress** → Rules (what you want)
* **Ingress Controller** → Engine (how it is executed)

Some popular Ingress Controllers:

* **NGINX Ingress Controller**
* **HAProxy Ingress**
* **Traefik**
* **AWS Load Balancer Controller** (for EKS)

---

## 🔹 How It Works

1. You deploy an **Ingress Controller** (e.g., NGINX) into your cluster.
2. You define an **Ingress resource** with routing rules.
3. The controller watches these resources and updates its load balancer configuration.
4. Incoming traffic hits the Ingress Controller → it checks the rules → forwards to the right **Service → Pod**.

---

## 🔹 Example Flow

Imagine you have two services:

* `service-a` (for `app1.example.com`)
* `service-b` (for `app2.example.com`)

You create an **Ingress resource** like this:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: demo-ingress
spec:
  rules:
  - host: app1.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: service-a
            port:
              number: 80
  - host: app2.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: service-b
            port:
              number: 80
```

👉 When someone visits:

* `app1.example.com` → traffic goes to `service-a`
* `app2.example.com` → traffic goes to `service-b`

---

## 🔹 Features of Ingress Controller

✅ Centralized traffic management
✅ Path-based and host-based routing
✅ SSL/TLS termination (HTTPS)
✅ Load balancing across multiple Pods
✅ Can apply rate-limiting, authentication, or WAF rules (depending on implementation)

---

## 🔹 Why Use It?

* Reduces complexity: one external load balancer instead of many.
* Cost-effective: saves money on multiple cloud load balancers.
* Flexibility: supports advanced traffic routing.

---

## 🔹 Visual Overview

```
                +-----------------------------+
                |     Internet (Clients)      |
                +--------------+--------------+
                               |
                               v
                     [Ingress Controller]
                               |
        +----------------------+------------------+
        |                                          |
 [Service A: app1]                          [Service B: app2]
        |                                          |
   [Pods running app1]                       [Pods running app2]
```

