# 📘 Routing Types: Port-based vs Path-based

When we expose applications or services (in **Kubernetes, Cloud Load Balancers, or traditional web servers**), we often need to decide **how to route incoming traffic**.
Two common methods are **Port-based Routing** and **Path-based Routing**.

---

## 🔹 1. Port-based Routing

### 📝 Definition

Port-based routing means **different applications are accessed via different ports** on the same host/IP.
The client specifies the port number in the request.

### 🔧 Example

* `http://example.com:8080` → routes to **App A**
* `http://example.com:9090` → routes to **App B**

Here, the **port number** decides which service/application gets the request.

### ✅ Advantages

* Simple to configure
* Useful when services don’t need domain/path rules
* No need for a reverse proxy if each app is bound to a different port

### ❌ Disadvantages

* Users must remember and use **port numbers** (not user-friendly)
* Limited by the number of available ports
* Harder to manage at scale

---

## 🔹 2. Path-based Routing

### 📝 Definition

Path-based routing means traffic is routed to **different backend services** based on the **URL path** of the request.

### 🔧 Example

* `http://example.com/app1` → routes to **App A**
* `http://example.com/app2` → routes to **App B**

Here, the **path in the URL** decides which service gets the request.

### ✅ Advantages

* More **user-friendly** (no ports in URLs)
* Scales well with multiple services
* Works seamlessly with **Ingress Controllers / API Gateways**
* Easy to integrate with domain-based routing (Host + Path)

### ❌ Disadvantages

* Requires a reverse proxy/load balancer (extra config)
* Slightly more complex than port-based routing

---

## 🔹 Quick Comparison

| Feature             | Port-based Routing                    | Path-based Routing                       |
| ------------------- | ------------------------------------- | ---------------------------------------- |
| **Routing Key**     | Port number (`:8080`, `:9090`)        | URL Path (`/app1`, `/app2`)              |
| **User Experience** | Less friendly (users must know ports) | More friendly (clean URLs)               |
| **Scalability**     | Limited (number of ports)             | High (any number of paths)               |
| **Setup**           | Simple (just expose ports)            | Needs proxy/load balancer (Ingress etc.) |
| **Use Case**        | Small setups, testing, local dev      | Production apps, multi-service platforms |

---

## 🔹 Visual Example

```
Port-based Routing:
   example.com:8080 → App A
   example.com:9090 → App B

Path-based Routing:
   example.com/app1 → App A
   example.com/app2 → App B
```

