# Learning Suggestions

- Review [this guide](https://martinfowler.com/architecture/) on martinfowler.com about software architecture.
- Go in depth with [How to learn API?](https://newsletter.techworld-with-milan.com/p/how-to-learn-api)
- [The Odin Project](https://www.theodinproject.com/paths/full-stack-ruby-on-rails) (aka TOP) has a great fullstack course using React & Ruby on Rails. 

---

# 🧠 [12-Factor App](https://12factor.net/) Cheat Sheet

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

<details><summary> ✅ .NET-Specific Practices </summary>

- `dotnet publish` for builds  
- Use Docker or GitHub Codespaces for local/prod parity  
- Configure with `appsettings.json` + environment variables  
- Use `dotnet ef database update` as a CI/CD admin process  
- Use Serilog or built-in logging to log to `Console` 

</details>

---

# 🧱 SOLID Principles Cheat Sheet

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

### 🧠 Single Responsibility Principle (SRP)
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

### 🔐 Open/Closed Principle (OCP)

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

### 🔁 Liskov Substitution Principle (LSP)

``` csharp
// ✅ Child classes should behave like their parents
public class Bird { public virtual void Fly() { ... } }

public class Sparrow : Bird { public override void Fly() { ... } }
// ❌ Ostrich : Bird -- breaks LSP if it throws when Fly is called

```

### ✂️ Interface Segregation Principle (ISP)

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

### 🔌 Dependency Inversion Principle (DIP)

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

# 🚀 DORA Metrics Cheat Sheet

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

## ✅ DORA in Practice (What to Track)

- 📦 **Deployment Frequency**: CI/CD pipeline metrics, GitHub Actions, or Azure DevOps stats  
- 🕒 **Lead Time**: Git commit to prod deploy (track via PRs or pipeline timestamps)  
- ⚠️ **Change Failures**: Tagged incidents, rollbacks, or hotfixes per deploy  
- 🔧 **Restore Time**: Incident duration logs, alert systems, or postmortem timelines

## 📈 Why Teams Use DORA

- Aligns engineering with **business outcomes**
- Supports **data-driven improvement**
- Enables **comparative benchmarking** across teams
- Drives a balance of **speed and stability**

## 🛠️ Tools That Support DORA

- **Version Control / CI:** GitHub, GitLab Bitbucket Azure DevOps, Jenkins, CircleCI
- **Observability:** New Relic, Datadog, Honeycomb
- **Incident Management:** PagerDuty, Opsgenie, Incident.io

</details>

---

# ⚡ Agile Manifesto Cheat Sheet

The **Agile Manifesto** is a foundational document for Agile software development, created in 2001 by 17 software practitioners. It emphasizes individuals, working software, collaboration, and adaptability.

## 🧭 4 Core Values

> "We are uncovering better ways of developing software by doing it and helping others do it."

| Value # | Preference                                       | Over                              |
|---------|--------------------------------------------------|------------------------------------|
| 1️⃣      | **Individuals and interactions**                | Processes and tools               |
| 2️⃣      | **Working software**                            | Comprehensive documentation       |
| 3️⃣      | **Customer collaboration**                      | Contract negotiation              |
| 4️⃣      | **Responding to change**                        | Following a plan                  |

> 💡 Note: This doesn’t mean the items on the right have no value—just that the items on the left are valued more.

## 📜 12 Agile Principles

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

## 🛠️ Related Resources

- [Official Agile Manifesto](https://agilemanifesto.org/)
- [Principles Behind the Manifesto](https://agilemanifesto.org/principles.html)
- [History of the Agile Manifesto](https://agilemanifesto.org/history.html)


---

# 👩‍💻 Notable Figures in Software Engineering

A curated list of influential thinkers who shaped software architecture, Agile, and modern practices.

## 🧠 Foundational Thinkers & Methodologists

| Name | Known For | Short Bio |
|------|-----------|-----------|
| [**Martin Fowler**](https://martinfowler.com) | Refactoring, Agile, Microservices | Renowned author and speaker on software architecture, known for popularizing microservices and Agile design patterns. |
| [**Kent Beck**](https://en.wikipedia.org/wiki/Kent_Beck) | XP, TDD, Agile Manifesto | Creator of Extreme Programming (XP), co-creator of Test-Driven Development (TDD), and one of the 17 Agile Manifesto authors. |
| [**Robert C. Martin**](https://cleancoder.com) ("Uncle Bob") | SOLID, Clean Code | Advocate of professional software development, author of *Clean Code* and co-author of the Agile Manifesto. |
| [**Grady Booch**](https://en.wikipedia.org/wiki/Grady_Booch) | UML, OOP | Co-developer of the Unified Modeling Language (UML) and a pioneer in object-oriented analysis and design. |
| [**Barry Boehm**](https://en.wikipedia.org/wiki/Barry_Boehm) | Spiral Model, COCOMO | Introduced the Spiral model of software development and contributed to software cost estimation methods. |
| [**Fred Brooks**](https://en.wikipedia.org/wiki/Fred_Brooks) | *The Mythical Man-Month* | Known for his classic book on software engineering, he coined "No Silver Bullet" and led IBM’s System/360 project. |

## ⚙️ Architecture & Microservices Influencers

| Name | Known For | Short Bio |
|------|-----------|-----------|
| [**Sam Newman**](https://samnewman.io) | *Building Microservices* | Industry expert and author focused on microservices architecture and cloud-native systems. |
| [**Vaughn Vernon**](https://vaughnvernon.co) | DDD, Event-Driven Architecture | Speaker and author on Domain-Driven Design and reactive systems, with deep experience in large-scale enterprise apps. |
| [**Gregor Hohpe**](https://www.enterpriseintegrationpatterns.com) | Enterprise Integration Patterns | Co-author of *Enterprise Integration Patterns*, he shapes large-scale systems design at Google and AWS. |
| [**Eric Evans**](https://www.domainlanguage.com) | Domain-Driven Design (DDD) | Coined the term DDD and authored the influential *Domain-Driven Design: Tackling Complexity in the Heart of Software*. |

---

