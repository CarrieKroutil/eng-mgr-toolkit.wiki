# 😍 Julia Evans

Julia Evans is an inspiring and interesting tech leader that excels at teaching topics in a bite size way using zines. She has also written a ton of blog posts and given talks worth checking out! [jvns.ca](https://jvns.ca/) --> [talks here](https://jvns.ca/talks/).

## Wizardzines

Check out Julia's [wizardzines](https://wizardzines.com) site for an extensive list of zines to learn technical topics, so fun!!

# 🧙 Software Architecture Styles

Software architecture styles are the foundational blueprints for constructing various software systems, ensuring they meet specific requirements and quality attributes.

The proper architecture keeps software aligned with your goals, ready for change, and resilient as technology and user needs evolve.

Here are the most common styles:

1. 𝗠𝗼𝗻𝗼𝗹𝗶𝘁𝗵𝗶𝗰. Builds the entire application as a single unit, where all functionalities and components are managed and served from one place.
1. 𝗦𝗲𝗿𝘃𝗶𝗰𝗲-𝗢𝗿𝗶𝗲𝗻𝘁𝗲𝗱 (𝗦𝗢𝗔). Divides a system into individual services, each providing specific functionalities and allowing them to communicate and interact, promoting reusability and easier management of each service independently.
1. 𝗖𝗼𝗺𝗽𝗼𝗻𝗲𝗻𝘁-𝗕𝗮𝘀𝗲𝗱. The software is built using different modular components, each providing a specific functionality, and these components can be easily replaced, updated, or modified without affecting the entire system.
1. 𝗗𝗶𝘀𝘁𝗿𝗶𝗯𝘂𝘁𝗲𝗱 𝗦𝘆𝘀𝘁𝗲𝗺𝘀. Divides and manages the software components across multiple machines or networks to provide a unified service, enhancing scalability and reliability.
1. 𝗘𝘃𝗲𝗻𝘁-𝗗𝗿𝗶𝘃𝗲𝗻. Designed to respond to events or messages, where components perform actions in response to receiving specific notifications, making the system reactive and capable of handling asynchronous operations.
1. 𝗜𝗻𝘁𝗲𝗿𝗽𝗿𝗲𝘁𝗲𝗿. It involves translating high-level code into machine code line by line, executing it directly rather than compiling it first, which provides flexibility but often comes at the cost of performance.
1. 𝗗𝗮𝘁𝗮-𝗰𝗲𝗻𝘁𝗿𝗶𝗰. Prioritizes the management and utilization of data, ensuring that data integrity, storage, and retrieval are optimized and the system’s functionalities are built around efficient data processing.

Each architectural style offers unique advantages and may be chosen based on the specific needs, challenges, and context of the software being developed.

_______
[LinkedIn post here](https://www.linkedin.com/posts/milanmilanovic_technology-softwareengineering-programming-activity-7350411302520946688-swWJ) Subscribe to [Dr Milan Milanović](https://www.linkedin.com/in/milanmilanovic?miniProfileUrn=urn%3Ali%3Afsd_profile%3AACoAAAC60lcBKfZlzaG-ANOWfpqXrwps720RKpc)'s weekly newsletter to get this image in full resolution. To join, tap the "Subscribe to newsletter" link in his bio.

<img width="1280" height="1538" alt="image" src="https://github.com/user-attachments/assets/5f31e381-cb53-427f-90e6-0ae22cfe4f10" />
([image source](https://media.licdn.com/dms/image/v2/D4D22AQEFHx6TbbM8Kg/feedshare-shrink_1280/B4DZffO_2XGYAo-/0/1751796941439?e=1755734400&v=beta&t=iVDN9w08j971-Wpdk0BKLLF48gzXjGDX0AG8vxgxJms))

# 🧠 [12-Factor App](https://12factor.net/)

A concise guide to building modern, portable, and cloud-native applications.

| #  | Factor               | Description                                                | TL;DR                     |
|----|----------------------|------------------------------------------------------------|---------------------------|
| 1  | **Codebase**         | One codebase tracked in version control, many deploys     | 🧾 One repo per app        |
| 2  | **Dependencies**     | Declare and isolate dependencies explicitly                | 📦 No global installs      |
| 3  | **Config**           | Store config in environment variables                      | 🔐 No secrets in code      |
| 4  | **Backing Services** | Treat services (DBs, queues, etc.) as attached resources   | 🔌 Swap without code change|
| 5  | **Build, Release, Run** | Separate build, release, and run stages                | 🏗️ Immutable releases      |
| 6  | **Processes**        | Execute app as one or more stateless processes             | 🚫 No sticky sessions      |
| 7  | **Port Binding**     | Self-host via port (don’t rely on external server)         | 🌐 App runs standalone     |
| 8  | **Concurrency**      | Scale via process model                                    | 📈 Run more instances      |
| 9  | **Disposability**    | Fast startup and graceful shutdown                         | ⚡ Resilient to crashes    |
| 10 | **Dev/Prod Parity**  | Keep environments as similar as possible                   | 🧪 Avoid "works on my machine" |
| 11 | **Logs**             | Treat logs as event streams                                | 📤 Write to stdout/stderr  |
| 12 | **Admin Processes**  | Run admin tasks as one-off processes                       | 🛠️ One-off commands for migrations, fixes |

🧩 Designed for portability, scalability, and maintainability across environments.

---

# 🧱 SOLID Principles

SOLID is a set of five design principles for writing maintainable, scalable, and robust object-oriented code.

---

| Letter | Principle | Description | TL;DR |
|--------|-----------|-------------|-------|
| **S**  | **Single Responsibility Principle** | A class should have **one reason to change** — it should do one thing. | 🎯 One job per class |
| **O**  | **Open/Closed Principle** | Software entities should be **open for extension, but closed for modification**. | 🧩 Add features without changing existing code |
| **L**  | **Liskov Substitution Principle** | Subclasses should be **substitutable** for their base classes without breaking functionality. | 🔁 Child classes behave like parents |
| **I**  | **Interface Segregation Principle** | Clients should not be forced to depend on **interfaces they do not use**. | ✂️ Small, focused interfaces |
| **D**  | **Dependency Inversion Principle** | Depend on **abstractions**, not concretions. High-level modules shouldn’t depend on low-level modules. | 🔌 Use interfaces and DI containers |

🧩 Following SOLID leads to cleaner, more testable, and flexible codebases.

<details><summary>  ✅ .NET Tips for Each Principle </summary>

🧠 **Single Responsibility Principle (SRP)**

```csharp
// ❌ Bad
public class ReportManager {
    public void GenerateReport() { }
    public void SaveToDatabase() { }
    public void EmailReport() { }
}

// ✅ Good
public class ReportGenerator { public string Generate() { ... } }
public class ReportSaver { public void Save(string report) { ... } }
public class ReportEmailer { public void Email(string report) { ... } }
```

🔐 **Open/Closed Principle (OCP)**

```csharp
// ✅ Add new strategies without modifying existing code
public interface IDiscountStrategy { decimal ApplyDiscount(decimal total); }

public class NoDiscount : IDiscountStrategy { ... }
public class SeasonalDiscount : IDiscountStrategy { ... }

public class Checkout {
    public decimal TotalAfterDiscount(decimal total, IDiscountStrategy strategy) {
        return strategy.ApplyDiscount(total);
    }
}
```

🔁 **Liskov Substitution Principle (LSP)**

``` csharp
// ✅ Child classes should behave like their parents
public class Bird { public virtual void Fly() { ... } }

public class Sparrow : Bird { public override void Fly() { ... } }
// ❌ Ostrich : Bird -- breaks LSP if it throws when Fly is called

```

✂️ **Interface Segregation Principle (ISP)**

``` csharp
// ❌ Bad: Too much in one interface
public interface IMultiFunctionPrinter {
    void Print(); void Scan(); void Fax();
}

// ✅ Good: Split responsibilities
public interface IPrinter { void Print(); }
public interface IScanner { void Scan(); }
public class SimplePrinter : IPrinter { ... }
```

🔌 **Dependency Inversion Principle (DIP)**

``` csharp
// ✅ Depend on abstractions, use DI
public interface IMessageSender { void Send(string message); }

public class EmailSender : IMessageSender { ... }

public class NotificationService {
    private readonly IMessageSender _sender;
    public NotificationService(IMessageSender sender) {
        _sender = sender;
    }
    public void Notify(string msg) => _sender.Send(msg);
}
```

</details>

---

# 🧩 Design Patterns 

**What Are Design Patterns?**
- **Design patterns** are proven, reusable solutions to common problems that occur in software design. They aren’t blueprints you can copy-and-paste, but templates for how to structure your code to solve a particular type of problem in a maintainable, flexible way.

**Where did they come from?**
- The **Gang of Four** (GoF) are four authors who coined and popularized the classic set of 23 object-oriented design patterns in their 1994 book, [Design Patterns](https://www.amazon.com/Design-Patterns-Elements-Reusable-Object-Oriented/dp/0201633612). 
- Learn more: [Wikipedia — Gang of Four design patterns](https://en.wikipedia.org/wiki/Design_Patterns#The_%22Gang_of_Four%22)

**Why Use Them?**
- **Consistency:** Teams speak a common “pattern” language.
- **Maintainability:** Encapsulate varying behavior and simplify future changes.
- **Scalability:** Promote loosely-coupled, well-organized code.
- **Best Practices:** Leverage decades of collective experience.

**Design Pattern Categories:**
1. **Creational** (object creation)
2. **Structural** (object composition)
3. **Behavioral** (object interaction)

Selecting the correct design pattern in software engineering is crucial for effective problem-solving. Let's learn more!

**1. Creational Patterns**

| Pattern | Definition | Example |
|---|---|---|
| [Singleton](https://refactoring.guru/design-patterns/singleton) | Ensure only one instance exists and is globally accessible. | A single `Logger` instance. |
| [Factory Method](https://refactoring.guru/design-patterns/factory-method) | Let subclasses decide which class to instantiate. | Creating MySQL or PostgreSQL connections based on config. |
| [Abstract Factory](https://refactoring.guru/design-patterns/abstract-factory) | Provide an interface for creating families of related objects without specifying concrete classes. | `UIFactory` producing Windows or Mac controls. |
| [Builder](https://refactoring.guru/design-patterns/builder) | Construct a complex object step by step. | Building a `House` with optional features. |
| [Prototype](https://refactoring.guru/design-patterns/prototype) | Create new objects by cloning a prototype instance. | Duplicating a document template. |

**2. Structural Patterns**

| Pattern | Definition | Example |
|---|---|---|
| [Adapter](https://refactoring.guru/design-patterns/adapter) | Convert one interface into another clients expect. | Wrapping a legacy payment API to match your interface. |
| [Composite](https://refactoring.guru/design-patterns/composite) | Treat individual objects and compositions uniformly. | File system directories and files in a tree. |
| [Proxy](https://refactoring.guru/design-patterns/proxy) | Control access to an object or defer its full initialization. | Lazy-loading a high-resolution image. |
| [Decorator](https://refactoring.guru/design-patterns/decorator) | Add responsibilities to objects dynamically. | Adding encryption to a data stream. |
| [Bridge](https://refactoring.guru/design-patterns/bridge) | Decouple an abstraction from its implementation. | Separating UI code from platform-specific drawing APIs. |

**3. Behavioral Patterns**

| Pattern | Definition | Example |
|---|---|---|
| [Strategy](https://refactoring.guru/design-patterns/strategy) | Encapsulate interchangeable algorithms and make them interchangeable. | Selecting between quicksort or mergesort at runtime. |
| [Observer](https://refactoring.guru/design-patterns/observer) | Notify dependent objects when an object’s state changes. | UI components updating when data models change. |
| [Command](https://refactoring.guru/design-patterns/command) | Encapsulate a request as an object to parameterize clients with queues or support undo. | Undo/redo actions in a text editor. |
| [State](https://refactoring.guru/design-patterns/state) | Alter an object’s behavior when its internal state changes. | Vending machine switching between “Waiting” and “Dispensing” states. |
| [Template Method](https://refactoring.guru/design-patterns/template-method) | Define the skeleton of an algorithm, deferring steps to subclasses. | A test framework’s setup/teardown sequence. |


How to select a design pattern:
![image](https://github.com/user-attachments/assets/9ec88eb1-7ff1-4189-bf3b-999c12a02e47)

Image source: [this LinkedIn post](https://www.linkedin.com/posts/milanmilanovic_technology-softwareengineering-programming-activity-7335553363557679104-vsOJ?utm_source=share&utm_medium=member_desktop&rcm=ACoAAAC6k4YBcBB2L7UNTKFJVbji1hi0SdK-jP4).

**See a complete catalog with lots of pictures of all the classic GoF patterns (and more) here:**  [Refactoring.Guru — Design Patterns Catalog](https://refactoring.guru/design-patterns/catalog).  

---

# 🚀 DORA Metrics

**DORA (DevOps Research & Assessment)** metrics are industry-standard KPIs for measuring software delivery performance. They help assess **velocity**, **stability**, and **resilience** in modern DevOps teams.

---

| Metric                    | What It Measures                                           | Why It Matters                                              | Elite Performance Benchmark      |
|--------------------------|------------------------------------------------------------|--------------------------------------------------------------|----------------------------------|
| **Deployment Frequency** | How often your team deploys code to production             | High frequency = faster value delivery                      | Multiple deploys per day         |
| **Lead Time for Changes**| Time from code commit to successfully running in prod      | Shorter time = more agile, less waste                       | < 1 day                          |
| **Change Failure Rate**  | % of deployments that result in degraded service/issues    | Low rate = higher quality and confidence                    | < 15%                            |
| **Time to Restore Service** | Time to recover from a production failure                | Fast recovery = better resilience and user trust            | < 1 hour                         |

💡 DORA metrics are a key part of building a **high-performing, resilient engineering culture**.

<details> <summary> Dora What / Why / Tools </summary>

✅ DORA in Practice (What to Track):

- 📦 **Deployment Frequency**: CI/CD pipeline metrics, GitHub Actions, or Azure DevOps stats  
- 🕒 **Lead Time**: Git commit to prod deploy (track via PRs or pipeline timestamps)  
- ⚠️ **Change Failures**: Tagged incidents, rollbacks, or hotfixes per deploy  
- 🔧 **Restore Time**: Incident duration logs, alert systems, or postmortem timelines

📈 Why Teams Use DORA:

- Aligns engineering with **business outcomes**
- Supports **data-driven improvement**
- Enables **comparative benchmarking** across teams
- Drives a balance of **speed and stability**

🛠️ Tools That Support DORA:

- **Version Control / CI:** GitHub, GitLab Bitbucket Azure DevOps, Jenkins, CircleCI
- **Observability:** New Relic, Datadog, Honeycomb
- **Incident Management:** PagerDuty, Opsgenie, Incident.io

</details>

---

# ⚡ Agile Manifesto

The **Agile Manifesto** is a foundational document for Agile software development, created in 2001 by 17 software practitioners. It emphasizes individuals, working software, collaboration, and adaptability.

🧭 4 Core Values:

> "We are uncovering better ways of developing software by doing it and helping others do it."

| Value # | Preference                                       | Over                              |
|---------|--------------------------------------------------|------------------------------------|
| 1️⃣      | **Individuals and interactions**                | Processes and tools               |
| 2️⃣      | **Working software**                            | Comprehensive documentation       |
| 3️⃣      | **Customer collaboration**                      | Contract negotiation              |
| 4️⃣      | **Responding to change**                        | Following a plan                  |

> 💡 Note: This doesn’t mean the items on the right have no value—just that the items on the left are valued more.

📜 12 Agile Principles:

1. **Satisfy the customer** through early and continuous delivery of valuable software.
2. **Welcome changing requirements**, even late in development.
3. **Deliver working software frequently**, from a couple of weeks to a couple of months.
4. **Business people and developers must work together** daily throughout the project.
5. **Build projects around motivated individuals**. Give them the environment and support they need.
6. **Face-to-face conversation** is the most efficient and effective method of conveying information.
7. **Working software is the primary measure of progress.**
8. **Agile processes promote sustainable development**. The team should maintain a constant pace indefinitely.
9. **Continuous attention to technical excellence** and good design enhances agility.
10. **Simplicity**—the art of maximizing the amount of work not done—is essential.
11. **Best architectures, requirements, and designs emerge from self-organizing teams.**
12. **Regularly reflect and adjust** behavior to become more effective.

🛠️ Related Resources:

- [Official Agile Manifesto](https://agilemanifesto.org/)
- [Principles Behind the Manifesto](https://agilemanifesto.org/principles.html)
- [History of the Agile Manifesto](https://agilemanifesto.org/history.html)

---

# 🌐 CNCF
The Cloud Native Computing Foundation (CNCF) is an open-source foundation under the Linux Foundation, created to support and promote cloud-native technologies.

🧱 “Cloud native” refers to applications that are:

- Containerized (e.g., Docker)
- Dynamically orchestrated (e.g., Kubernetes)
- Microservice-based (modular and loosely coupled)
- Resilient, scalable, and observable

"Graduated" projects are mature, widely adopted, and have strong community governance.

🚀 Key Graduated Projects:

| Project | Category | What It Does |
|--------|----------|--------------|
| [**Kubernetes**](https://kubernetes.io/) | Container Orchestration | Automates deployment, scaling, and management of containerized applications. |
| [**Prometheus**](https://prometheus.io/) | Monitoring | Metrics-based monitoring system with time-series database and alerting. |
| [**Envoy**](https://www.envoyproxy.io/) | Service Proxy / Mesh | Modern, high-performance edge and service proxy (used in Istio). |
| [**etcd**](https://etcd.io/) | Key-Value Store | Consistent and distributed KV store, used as Kubernetes’ backing store. |
| [**Helm**](https://helm.sh/) | Package Manager | "The apt/yum/homebrew of Kubernetes" – manages K8s apps using charts. |
| [**containerd**](https://containerd.io/) | Container Runtime | Industry-standard container runtime used by Docker, Kubernetes. |
| [**CoreDNS**](https://coredns.io/) | DNS | DNS server used in Kubernetes for service discovery. |
| [**Fluentd**](https://www.fluentd.org/) | Logging | Unified logging layer to collect, transform, and route logs. |
| [**OpenTelemetry**](https://opentelemetry.io/) | Observability | Standardized framework for tracing, metrics, and logs (successor to OpenTracing). |
| [**gRPC**](https://grpc.io/) | Communication | High-performance, language-neutral RPC framework. |
| [**Linkerd**](https://linkerd.io/) | Service Mesh | Lightweight and performant service mesh alternative to Istio. |
| [**Rook**](https://rook.io/) | Storage Orchestration | Cloud-native storage orchestrator for Ceph and others. |
| [**Argo**](https://argoproj.github.io/) | CI/CD & Workflows | Kubernetes-native tools for workflows, GitOps, and progressive delivery. |
| [**Vitess**](https://vitess.io/) | Database | Scalable MySQL clustering system for cloud-native environments. |
| [**TUF**](https://theupdateframework.io/) | Security | Framework to secure software update systems (used in Docker, PyPI, etc.). |
| [**Jaeger**](https://www.jaegertracing.io/) | Tracing | Distributed tracing system for monitoring microservices (from Uber). |
| [**Thanos**](https://thanos.io/) | Monitoring | Highly available Prometheus setup with long-term storage. |

🚀 Why Should Developers Use CNCF Projects?

1. Battle-Tested Tools
Most CNCF graduated projects (like Kubernetes, Prometheus, Envoy) are used at massive scale by companies like Google, Netflix, and Uber.
2. Interoperability
Projects follow open standards and often work well together. E.g.,:
    - Kubernetes + Prometheus + Fluentd = full observability
    - Helm for packaging your app on Kubernetes
3. Community and Governance
CNCF projects are vendor-neutral and maintained by large communities, which avoids lock-in and fosters transparency.
4. Production Readiness
Graduated CNCF projects meet rigorous criteria for security, maintainability, adoption, and community support.
5. Dev Productivity and Reliability
Using CNCF projects enables:
    - CI/CD automation with tools like Argo
    - Scalability with Kubernetes
    - Observability with OpenTelemetry and Jaeger
    - Resilience and failover with service meshes like Linkerd

🧠 Learn More:

- 🌐 [CNCF Projects Page](https://www.cncf.io/projects/)
- 📊 [CNCF Cloud Native Landscape](https://landscape.cncf.io/)
- 🏆 [CNCF Graduation Criteria](https://github.com/cncf/toc/blob/main/process/graduation_criteria.adoc)

---

# 🌐 HTTP 

HTTP vs HTTP/2 vs HTTP/3 — What’s the Difference?

This guide explains how HTTP has evolved across major versions, comparing **HTTP/1.1**, **HTTP/2**, and **HTTP/3** in terms of performance, capabilities, and transport protocols.

🔍 Version Overview:

| Version      | Released | Transport Layer    | Key Improvements                                            | Use Today?       |
|--------------|----------|--------------------|-------------------------------------------------------------|------------------|
| **HTTP/1.1** | 1997     | **TCP**            | Keep-alive connections, chunked transfers                   | ✅ Still common   |
| **HTTP/2**   | 2015     | **TCP**            | Multiplexing, header compression, binary framing, server push | ✅ Widely adopted |
| **HTTP/3**   | 2022     | **QUIC over UDP**  | Eliminates TCP head-of-line blocking, encrypted by default   | 🚀 Growing fast   |

📜 HTTP/1.1 – The Original Workhorse:

- Based on **text-based** communication
- One request per connection (slow)
- Introduced:
  - **Keep-alive** connections
  - **Chunked transfer encoding**
- **Problem**: suffers from **head-of-line blocking** — one slow request can delay others

> 👴 Still widely used, especially in older systems and servers.

⚡ HTTP/2 – Faster, Binary, Smarter:

- Still uses **TCP**, but introduces:
  - ✅ **Multiplexing**: multiple requests over one connection
  - ✅ **HPACK**: header compression
  - ✅ **Binary framing**: more efficient parsing
  - ✅ **Server push**: send assets before client requests them
- **Problem**: still suffers from TCP’s **head-of-line blocking**

> 🏃 Faster than HTTP/1.1, and widely supported across modern browsers and servers.

🚀 HTTP/3 – Built for Speed with QUIC:

- Uses **QUIC**, a new protocol built on **UDP**
- Key features:
  - ✅ No head-of-line blocking (QUIC handles streams independently)
  - ✅ Encrypted by default (uses **TLS 1.3**)
  - ✅ Faster connection setup (**0-RTT handshake**)
  - ✅ Resilient to network switching (e.g. Wi-Fi to mobile)

> 🌐 Supported by Chrome, Firefox, Safari, Cloudflare, and modern CDN and browser stacks.

🔁 Summary Comparison Table:

| Feature                     | **HTTP/1.1**   | **HTTP/2**       | **HTTP/3**            |
|-----------------------------|----------------|-------------------|------------------------|
| **Transport Layer**         | TCP            | TCP               | **QUIC (over UDP)**    |
| **Multiplexing**            | ❌ No          | ✅ Yes             | ✅ Yes                 |
| **Header Compression**      | ❌ No          | ✅ HPACK           | ✅ QPACK               |
| **Server Push**             | ❌ No          | ✅ Yes             | ⚠️ Limited             |
| **Encryption Required**     | ❌ Optional    | ❌ Optional        | ✅ Always (TLS 1.3)     |
| **Fixes HOL Blocking**      | ❌ No          | ❌ No (TCP-bound)  | ✅ Yes                 |
| **Connection Speed**        | 🐢 Slow        | 🚀 Fast            | ⚡ Faster              |

📚 Learn More:

- [HTTP/2 Overview – Cloudflare](https://developers.cloudflare.com/http/http2/)
- [HTTP/3 Overview – Cloudflare](https://developers.cloudflare.com/http/http3/)
- [QUIC – Wikipedia](https://en.wikipedia.org/wiki/QUIC)
- [IETF HTTP Working Group](https://httpwg.org/)

---

# Communication Protocols

```mermaid
graph TD

  subgraph Web_API_Request_Response
    HTTP
    REST
    SOAP
    GraphQL
  end

  subgraph RPC_Service_to_Service
    RPC
    gRPC
  end

  subgraph RealTime_Streaming
    WebSocket
  end

  subgraph Messaging_Queuing
    AMQP
  end

  subgraph Transport_Layer
    TCP
    UDP
  end

  REST --> HTTP
  SOAP --> HTTP
  GraphQL --> HTTP
  gRPC --> TCP
  WebSocket --> TCP
  AMQP --> TCP
  HTTP --> TCP
```

Comparing Communication Protocols in Web and Distributed Systems:

| Method / Style     | Analogy                          | What is it?                      | Message Delivery              | Direction              | Delivery Guarantee?    | Message Order? | Real-Time?         | Streaming?     | Best For                         | Stands For                        | Year |
|--------------------|----------------------------------|----------------------------------|-------------------------------|------------------------|------------------------|----------------|---------------------|----------------|----------------------------------|-----------------------------------|------|
| HTTP 🌍            | Sending a postcard 🌅             | Foundation of web communication  | Request/response              | One-time request       | ✅ via TCP             | Yes            | ❌                  | No             | Web browsers, basic APIs         | HyperText Transfer Protocol       | 1991 |
| REST 📬            | Mailing a letter 📬              | HTTP API style                   | Request/response over HTTP    | One-time request       | ✅ via TCP             | Yes            | ❌                  | No             | Web services, CRUD APIs          | Representational State Transfer   | 2000 |
| SOAP 🧼            | Certified mail 🧼                | XML-based enterprise API protocol | Request/response over HTTP    | One-time request       | ✅ via TCP             | Yes            | ❌                  | No             | Legacy systems, enterprise APIs  | Simple Object Access Protocol     | 1998 |
| GraphQL 🧠         | Smart menu ordering 🧠           | Query language for APIs           | Query over HTTP               | One-time dynamic       | ✅ via TCP             | Yes            | ❌ (client refresh) | No             | Flexible frontends, modern APIs  | Graph Query Language              | 2015 |
| RPC 📞             | Calling a robot 📞               | Remote command style             | Function-style over HTTP      | One-time or streaming  | ✅ via TCP             | Yes            | ⚠️ Some streaming   | Yes            | Microservices, internal APIs     | Remote Procedure Call             | 1984 |
| gRPC ⚡            | Super-fast robot call ⚡          | Modern RPC over HTTP/2           | Binary messages over HTTP/2   | One-time or streaming  | ✅ via TCP             | Yes            | ✅ (with streams)   | ✅ Client/server/bidirectional | Microservices, low-latency comms | gRPC Remote Procedure Call        | 2015 |
| WebSocket 🎧       | Walkie-talkie 🎧                 | Real-time 2-way channel           | Bidirectional data stream     | Full-duplex            | ✅ via TCP             | Yes            | ✅ Yes              | Yes            | Chat, games, live dashboards     | WebSocket Protocol                | 2011 |
| AMQP 📦            | Conveyor belt 📦                 | Message queue protocol           | Queued delivery via broker    | Asynchronous           | ✅ via broker + TCP    | Usually        | ⚠️ Not real-time     | No             | Background jobs, IoT, logs       | Advanced Message Queuing Protocol | 2003 |
| TCP 🔌             | Road everything drives on 🔌     | Transport protocol                | Low-level packet delivery     | Two-way                | ✅ Built-in            | Yes            | ✅ Low-level        | Yes            | Moving any kind of data          | Transmission Control Protocol     | 1974 |
| UDP 🛴             | Scooter tossing notes 🛴         | Lightweight, unreliable protocol | Unreliable packet delivery    | One-way (fire-and-forget) | ❌ No              | ❌ No         | ✅ Super fast       | No             | Games, video, voice, IoT         | User Datagram Protocol            | 1980 |

This table compares common communication styles used in modern systems — from traditional APIs to real-time messaging and transport-level protocols. It helps clarify what each one is, how it works, and where it’s best used.

🔄 **Communication Direction Modes in Web Protocols:**

| Duplex Mode     | Meaning                            | Real-World Analogy          | Example Protocols/Tech     | Notes                                                                 |
|------------------|-------------------------------------|------------------------------|-----------------------------|-----------------------------------------------------------------------|
| **Simplex**      | One-way communication only          | TV broadcast                 | HTTP, REST, SOAP           | Client sends request, server responds — no continuous conversation.  |
| **Half-duplex**  | Two-way, but only one side at a time| Walkie-talkie                | Some legacy polling systems | Each side waits for the other to finish before replying.              |
| **Full-duplex**  | Two-way, simultaneous communication | Phone call, video chat       | WebSocket, gRPC streaming, SignalR | Both client and server can send messages at the same time.            |

---

# 🐳 Docker

<p align="center">
  <img src="https://github.com/user-attachments/assets/7e4bafe6-e0e8-457d-b4b5-bc0044e09ea7" alt="Docker overview" width="400"/>
</p>

Above is a diagram that lays out Docker’s core concepts, depicted below:

- Docker Client: The user-facing CLI or GUI that you run commands with (e.g., docker build, docker run).
- Docker Daemon: Listens for client requests, manages Docker objects (images, containers, volumes, networks).
- Dockerfile: A declarative script defining how to build a Docker image layer by layer.
- Images: Immutable, versioned templates built from Dockerfiles.
- Containers: Running instances of images, isolated filesystem/processes.
- Registry: (e.g., Docker Hub, self-hosted) A place to push/pull images.
- Volumes & Networks:
    - Volumes: Persistent storage for containers.
    - Networks: Allow containers to communicate securely and flexibly.

---

# Kubernetes (K8S)

<p align="center">
  <img src="https://github.com/user-attachments/assets/258efc5b-6088-419e-97ef-93d29e81ba58" alt="Terraform overview" width="400"/>
</p>


Above is a visual overview of Kubernete's core components in one diagram, depicting: 

- Control Plane
    - API Server: The front door for all cluster commands.
    - Scheduler: Assigns Pods to Nodes based on resource needs.
    - Controller Manager: Ensures desired state (Deployments, ReplicaSets) matches reality.
- Worker Nodes
    - Kubelet: Agent that runs on each node, watches for Pod specs.
    - Container Runtime: (e.g., containerd) Launches containers.
    - Pods: The smallest deployable units, grouping one or more containers.
- Key Resources
    - Deployment: Declaratively manages Pods and ReplicaSets for rolling updates.
    - Service: Stable network endpoint to expose Pods.
    - Ingress: Rules for routing external HTTP(S) traffic.
    - ConfigMaps & Secrets: Inject configuration data and sensitive info.
    - Volumes: Persistent storage attached to Pods.

---

# Terraform

<p align="center">
  <img src="https://github.com/user-attachments/assets/092af369-febe-44d3-a063-0595b7c9b457" alt="Terraform overview" width="600"/>
</p>

Above is a diagram illustrating Terraform’s core concepts, depicted below:

- Terraform CLI: The command-line interface (`terraform init`, `plan`, `apply`) that reads your configuration.
- `.tf` Files: Human-written HCL configuration declaring resources and modules.
- Providers: Plugins that enable Terraform to manage different infrastructure platforms (AWS, Azure, Kubernetes, etc.).
- Modules: Reusable, composable packages of `.tf` files to structure and share your infrastructure code.
- State: The state file (`terraform.tfstate`) that tracks real-world resources and their attributes.
- Backend: Where you store state (local, S3, Terraform Cloud) and how you manage locking and remote operations.
- Resource Graph: Internal dependency graph Terraform builds to determine the correct order of operations.
- Plan & Apply: Two-step execution—`plan` previews changes; `apply` makes them live.

Learn More:

- [YouTube: Terraform Basics](https://www.youtube.com/watch?v=_45W3Z8XWL4)
- [YouTube: Using Terraform with Azure](https://www.youtube.com/watch?v=6oJzsBl_-so)

---

# 👩‍💻 Notable Figures in Software Engineering

A curated list of influential thinkers who shaped software architecture, Agile, and modern practices.

🧠 Foundational Thinkers & Methodologists:

| Name | Known For | Short Bio |
|------|-----------|-----------|
| [**Martin Fowler**](https://martinfowler.com) | Refactoring, Agile, Microservices | Renowned author and speaker on software architecture, known for popularizing microservices and Agile design patterns. |
| [**Kent Beck**](https://en.wikipedia.org/wiki/Kent_Beck) | XP, TDD, Agile Manifesto | Creator of Extreme Programming (XP), co-creator of Test-Driven Development (TDD), and one of the 17 Agile Manifesto authors. |
| [**Robert C. Martin**](https://cleancoder.com) ("Uncle Bob") | SOLID, Clean Code | Advocate of professional software development, author of *Clean Code* and co-author of the Agile Manifesto. |
| [**Grady Booch**](https://en.wikipedia.org/wiki/Grady_Booch) | UML, OOP | Co-developer of the Unified Modeling Language (UML) and a pioneer in object-oriented analysis and design. |
| [**Barry Boehm**](https://en.wikipedia.org/wiki/Barry_Boehm) | Spiral Model, COCOMO | Introduced the Spiral model of software development and contributed to software cost estimation methods. |
| [**Fred Brooks**](https://en.wikipedia.org/wiki/Fred_Brooks) | *The Mythical Man-Month* | Known for his classic book on software engineering, he coined "No Silver Bullet" and led IBM’s System/360 project. |

⚙️ Architecture & Microservices Influencers:

| Name | Known For | Short Bio |
|------|-----------|-----------|
| [**Sam Newman**](https://samnewman.io) | *Building Microservices* | Industry expert and author focused on microservices architecture and cloud-native systems. |
| [**Vaughn Vernon**](https://vaughnvernon.co) | DDD, Event-Driven Architecture | Speaker and author on Domain-Driven Design and reactive systems, with deep experience in large-scale enterprise apps. |
| [**Gregor Hohpe**](https://www.enterpriseintegrationpatterns.com) | Enterprise Integration Patterns | Co-author of *Enterprise Integration Patterns*, he shapes large-scale systems design at Google and AWS. |
| [**Eric Evans**](https://www.domainlanguage.com) | Domain-Driven Design (DDD) | Coined the term DDD and authored the influential *Domain-Driven Design: Tackling Complexity in the Heart of Software*. |

🧑‍💻 Developer-Centric Influencers & Community Builders:

| Name | Known For | Short Bio |
|------|-----------|-----------|
| [**Scott Hanselman**](https://www.hanselman.com/) | .NET, Developer Advocacy | Microsoft developer advocate, educator, and host of *Hanselminutes* podcast. |
| [**Jeff Atwood**](https://blog.codinghorror.com/) | Stack Overflow, Coding Horror Blog | Co-founder of Stack Overflow and Discourse; strong voice for human-friendly software. |
| [**Jon Skeet**](https://codeblog.jonskeet.uk/) | Stack Overflow, C# Knowledge | Legendary contributor on Stack Overflow; known for C# deep dives and clear technical writing. |
| [**Dan North**](https://dannorth.net/) | BDD, Delivery Thinking | Creator of Behavior-Driven Development (BDD); focused on communication and delivery. |
| [**Charity Majors**](https://charity.wtf/) | Observability, DevOps Culture | Co-founder of Honeycomb.io; outspoken advocate for operability and observability. |


---

# 📘 Software Engineering Learning Path & Book List

Upskill in Agile, software architecture, DevOps, microservices, and the .NET ecosystem with this curated, structured reading list. Each book includes a brief explanation of **why it’s valuable**, along with a **suggested order of learning**.

---

🧭 Learning Path Overview:

| Stage | Focus |
|-------|-------|
| 1️⃣ Start Here | Agile, Clean Code, and Engineering Culture |
| 2️⃣ Next Steps | Architecture, Microservices, and Cloud Patterns |
| 3️⃣ Deepen & Scale | DevOps, DORA Metrics, and Production Systems |
| 4️⃣ Specialized & Platform | .NET, MassTransit, Refit, AKS, Azure, CI/CD |

1️⃣ Start Here – Core Engineering Mindset & Agile Principles:

| Book | Why / Value |
|------|-------------|
| [**The Pragmatic Programmer**](https://pragprog.com/titles/tpp20/the-pragmatic-programmer-20th-anniversary-edition/) | Timeless guidance on becoming a better, more adaptive engineer—great for instilling habits that scale with you. |
| [**Clean Code**](https://www.oreilly.com/library/view/clean-code-a/9780136083238/) | A must-read for writing maintainable, readable, and testable code. |
| [**Extreme Programming Explained**](https://www.amazon.com/Extreme-Programming-Explained-Embrace-Change/dp/0321278658) | Learn how Agile really works, not just in theory. Shows the developer’s role in creating feedback-driven teams. |
| [**Accelerate**](https://itrevolution.com/products/accelerate) | Evidence-based research behind what makes software teams elite (home of DORA metrics). Start here to understand why DevOps and agility matter. |

2️⃣ Next Steps – Architecture, DDD, and Microservices:

| Book | Why / Value |
|------|-------------|
| [**Domain-Driven Design**](https://www.oreilly.com/library/view/domain-driven-design-tackling/0321125215/) — Eric Evans | Understand the philosophy of building systems around the business domain. A foundational book. |
| [**Implementing Domain-Driven Design**](https://www.oreilly.com/library/view/implementing-domain-driven-design/9780133039900/) — Vaughn Vernon | A more practical, code-heavy take on DDD, excellent for developers. |
| [**Building Microservices**](https://samnewman.io/books/building_microservices/) — Sam Newman | The microservices bible. Learn how to break down monoliths and handle real-world distributed system challenges. |
| [**Software Architecture: The Hard Parts**](https://www.oreilly.com/library/view/software-architecture-the/9781492086888/) | A deep dive into architectural trade-offs—essential for scaling decisions. |

3️⃣ Deepen & Scale – DevOps, Observability & Production Readiness:

| Book | Why / Value |
|------|-------------|
| [**The Phoenix Project**](https://itrevolution.com/products/the-phoenix-project) | A novel that brings DevOps concepts to life in a business-friendly way. |
| [**The Unicorn Project**](https://itrevolution.com/products/the-unicorn-project) | A follow-up from the developer's point of view, focused on flow, feedback, and simplicity. |
| [**Site Reliability Engineering**](https://sre.google/books/) | Learn how high-performing companies operate production systems at scale. |
| [**Team Topologies**](https://teamtopologies.com/book) | Helps with designing teams to scale software delivery—ideal for leadership and architecture roles. |

4️⃣ Specialized & Platform Topics – .NET, Azure, and Tooling:

| Book | Why / Value |
|------|-------------|
| [**Pro ASP.NET Core 7**](https://www.apress.com/book/9781484279565) | One of the best practical guides for ASP.NET Core—from fundamentals to advanced scenarios. |
| [**Hands-On RESTful APIs with ASP.NET Core 7**](https://www.packtpub.com/product/hands-on-restful-api-design-patterns-and-best-practices/9781803230476) | Learn how to design and build clean, maintainable APIs using modern .NET and async patterns. |
| [**Cloud Native .NET**](https://www.manning.com/books/cloud-native-net) | Great intro to building cloud-native apps in .NET using DAPR, containers, and MassTransit. |
| [**Azure for Architects**](https://www.packtpub.com/product/azure-for-architects-third-edition/9781800208294) | Helps you understand when to use App Services vs AKS, hybrid deployments, and security implications. |

🐰 Random Suggestions:

- Review [this guide](https://martinfowler.com/architecture/) on martinfowler.com about software architecture.
- Read Coding Horror and key blogs like [Falling into the pit of success](https://blog.codinghorror.com/falling-into-the-pit-of-success/).
- Go in depth with [How to learn API?](https://newsletter.techworld-with-milan.com/p/how-to-learn-api)
- [The Odin Project](https://www.theodinproject.com/paths/full-stack-ruby-on-rails) (aka TOP) has a great fullstack course using React & Ruby on Rails. 

---
