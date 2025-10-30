# 🧩 REST + HTTP Semantics Crib Sheet  
*Reference by [stuartpaton.dev](https://stuartpaton.dev) | built-by-patons02*  

---

## 1️⃣ REST (Fielding Dissertation, Chapter 5)

### 🧠 Definition
**Representational State Transfer (REST)** is an *architectural style for distributed hypermedia systems*, derived by applying constraints to optimise **scalability**, **simplicity**, **visibility**, and **evolvability**.  
It forms the conceptual foundation of the modern Web.

---

### 🧱 Derivation Sequence (Figures 5-1 → 5-9)

| Step | Constraint | Purpose / Benefit |
|------|-------------|------------------|
| 1️⃣ | **Client–Server** | Separates UI from data storage; improves portability & scalability. |
| 2️⃣ | **Stateless** | Each request carries full context; improves scalability & reliability. |
| 3️⃣ | **Cache** | Enables reuse of responses; improves latency & network efficiency. |
| 4️⃣ | **Uniform Interface** | Standardises methods and URIs; simplifies architecture. |
| 5️⃣ | **Layered System** | Allows proxies & gateways; improves encapsulation & fault-isolation. |
| 6️⃣ | **Code-on-Demand (optional)** | Servers can send executable code; extends client capability. |

> **Combine all → REST**, a hybrid style for distributed hypermedia systems.

---

### 🧩 REST Architectural Elements (Tables 5-1 → 5-3)

#### Data Elements
| Concept | Description | Example |
|----------|--------------|---------|
| **Resource** | Abstract entity identified by URI | `/users/1234` |
| **Representation** | Transferable state of resource | JSON, HTML, image |
| **Resource Metadata** | Info about resource state | `ETag`, `Last-Modified` |
| **Representation Metadata** | Info about representation | `Content-Type`, `Cache-Control` |
| **Control Data** | Governs message handling | Auth headers, caching hints |

#### Connectors
| Connector | Role | Example |
|------------|------|---------|
| **Client Connector** | Sends requests | `fetch()` API, HTTP client |
| **Server Connector** | Receives requests | Web server |
| **Cache** | Stores reusable representations | Browser cache, CDN |
| **Resolver** | Translates URI → address | DNS, URI resolver |
| **Tunnel** | Pass-through without interpretation | HTTPS tunnel |

#### Components
| Component | Description | Example |
|------------|-------------|---------|
| **User Agent** | End-user client | Browser |
| **Origin Server** | Authoritative resource server | Web server / API backend |
| **Proxy** | Forwards & filters requests | Corporate proxy |
| **Gateway** | Protocol translator | API gateway (REST ↔ SOAP) |
| **Cache Component** | Dedicated caching entity | CDN edge node |

---

### 🔄 Process View (Figure 5-10)

`User Agent → Client Connector → [Proxy/Cache/Gateway] → Server Connector → Origin Server`

- Stateless request/response model  
- Each message is self-descriptive  
- Intermediaries may cache or transform transparently  
- Hypermedia links drive application state  

---

### ⚖️ Constraint vs Property Matrix (Table 5-4)

| Constraint | Gains | Trade-offs |
|-------------|--------|-------------|
| **Client–Server** | Separation, evolvability | Adds latency |
| **Stateless** | High scalability, visibility | Message overhead |
| **Cache** | High performance | Stale data risk |
| **Uniform Interface** | Simplicity, decoupling | Less efficiency |
| **Layered System** | Scalability, encapsulation | Extra hops |
| **Code-on-Demand** | Extensibility | Reduced visibility & reliability |

---

### 🧮 Optimised System Qualities
| Quality | Enabled by | Outcome |
|----------|-------------|----------|
| **Scalability** | Stateless + Layered + Cache | Web-scale distribution |
| **Performance** | Cache + Layered | Reduced latency & load |
| **Simplicity** | Uniform Interface | Easier integration |
| **Evolvability** | Client–Server split | Independent deployment |
| **Visibility** | Self-descriptive messages | Easier debug & monitoring |
| **Reliability** | Statelessness + Isolation | Robust recovery |

---

### 🧭 Uniform Interface Sub-Constraints
1. Resource identification (URI)  
2. Manipulation via representations  
3. Self-descriptive messages (metadata)  
4. Hypermedia as the Engine of Application State (HATEOAS)

---

## 2️⃣ HTTP Semantics (RFC 9110)

### 🧠 Overview
Defines HTTP’s **shared semantics** across all protocol versions (HTTP/1.1, HTTP/2, HTTP/3).  
Obsoletes RFC 7231 and related documents.  
Specifies the behaviour of resources, representations, messages, methods, status codes & header fields.

---

### 📘 Core Concepts

| Concept | Description |
|----------|-------------|
| **Resource** | Target of a request, identified by URI. |
| **Representation** | The state of a resource exchanged in a message. |
| **Messages** | Self-descriptive requests and responses. |
| **Statelessness** | Each request is independent at protocol level. |
| **Methods** | Standard verbs (GET, POST, PUT, DELETE, PATCH, HEAD, OPTIONS). |
| **Status Codes** | Uniform response semantics (200, 201, 204, 400, 404, 500…). |
| **Caching** | `Cache-Control`, `ETag`, `Last-Modified`, `Expires`. |
| **Content Negotiation** | `Accept`, `Content-Type`, `Accept-Language`, etc. |
| **Extensibility** | New methods and headers via IANA registries. |

---

### 🔐 Key Semantic Properties

| Category | Examples | Notes |
|-----------|-----------|-------|
| **Safe Methods** | GET, HEAD | No resource state change. |
| **Idempotent Methods** | GET, PUT, DELETE, HEAD, OPTIONS | Same effect no matter how many times called. |
| **Cacheable Responses** | 200 OK, 203, 204, 206, 300, 301, 404, 410 | Respect Cache-Control & validators. |
| **Negotiation** | Content, language, encoding | Enables representation selection. |
| **Extensible Fields** | Custom headers safe via registration process. |

---

## 3️⃣ REST ↔ HTTP Mapping

| REST Constraint | HTTP Mechanism / Support | Practical Implication |
|------------------|--------------------------|-----------------------|
| **Client–Server** | Request/response model defines roles | UI and data logic separated |
| **Stateless** | Each request complete in itself | Scalable, easy load-balancing |
| **Cache** | Caching directives & validators | Reduced latency & network load |
| **Uniform Interface** | Methods, URIs, media types, status codes | Simplicity, evolvability |
| **Layered System** | Proxies, gateways, CDNs supported | Scalability, encapsulation |
| **Code-on-Demand** | Browsers download JS etc | Optional client extensibility |

---

## 4️⃣ Mnemonics & Teaching Hooks

**Mnemonics**  
- `C–S–S–C–L–U–(C)` → Client-Server, Stateless, Cache, Layered, Uniform, (Code)  
- `R²C²H` → Resource, Representation, Connector, Component, Hypermedia  

**Analogies**  
- REST ≈ Postal system — each letter (request) self-contained and routable.  
- HTTP ≈ Postal rules — defines addressing, handling, and delivery protocol.  

**Teaching Tips**  
- Begin with REST conceptual architecture → then map to HTTP implementation.  
- Show examples of proper method use and content negotiation.  
- Highlight trade-offs and anti-patterns (e.g., RPC over POST).  

---

## 5️⃣ Quick Reference Summary

| Quality | REST Constraint | HTTP Feature |
|----------|----------------|--------------|
| **Scalability** | Stateless, Layered, Cache | Stateless requests, proxies, CDNs |
| **Performance** | Cache | `Cache-Control`, `ETag` |
| **Visibility** | Stateless, Uniform Interface | Self-descriptive messages |
| **Evolvability** | Client-Server split | Independent clients and servers |
| **Extensibility** | Code-on-Demand | Browser scripts, dynamic clients |

---

**HTTP embodies REST** — statelessness, caching, uniform interfaces, and layered intermediaries are the core reasons the Web scaled globally.

---

*End of Crib Sheet | stuartpaton.dev | built-by-patons02*