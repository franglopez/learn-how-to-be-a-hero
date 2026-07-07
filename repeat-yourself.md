# Repeated yourself

## Overview

DRY is a well-known rule in software engineering. But there is a catch. It's not free. I explore which scenarios
where the solution is more expensive than repeating yourself.

## Core Concepts

### DRY "Don't Repeat Yourself"
Principle popularized by Andy Hunt and Dave Thomas in "The Pragmatic Programmer" (1999):
- Every piece of knowledge must have a single, unambiguous, authoritative representation within a system

It aims to reduce repetition of information that is likely to change, improving maintenance:
 * Less redundant code.
 * More reusable code.
 * Reduce bug rate.

### The Trade-off

DRY has an inherent cost:
* The coordination tax between teams.
* Tight coupling between components in a shared component.
* New business requirement that the abstraction is not flexible enough.

### The asymmetry of the decision.
Moving from repeated code to abstraction is cheaper than moving from abstraction to repeated code.
Once an abstraction is created, every caller is coupled to it. As new callers are added, the coupling 
becomes stronger and splitting it back is hard. So when in doubt, it's better to keep the code duplicated. 
Premature abstraction is expensive.

### What is repeat?
Two sections or code could appear to be the same, but they are not the same. 
They can evolve differently tomorrow. This is called **incidental duplication**. Code that looks the same but encodes different knowledge 
* Inherent duplication wants to be addressed.
* Incidental duplication needs to be left alone.

In early stages it is difficult to differentiate between both scenarios:
 * The two call sites are owned by different teams or driven by different stakeholders.
 * The reason for the logic is different on each side. Even the code looks identical.
 * You can imagine a future where 1 side change and not the other

When these signals are present is better to repeat yourself until it becomes clear over time, If the 
abstraction emerges from real evidence you do it. If not, you lost nothing.

### When to Abstract: The Rule of Three

Don't abstract on the first duplication. Wait for evidence:

**Signals to Abstract:**
1. **Third identical change** - Same code changed for the same reason three times ("three strikes rule")
2. **Same changelog** - All duplicates consistently get the same updates
3. **Single owner** - Same team/stakeholder drives all instances
4. **Identical bug fixes** - When you fix it in one place, you always fix it everywhere

**Signals to Keep Duplicated:**
1. **Different stakeholders** - Each instance owned by different teams
2. **Divergent changes** - One side changes while the other stays stable
3. **Different reasons** - Code looks the same but serves different purposes
4. **Cross-team coordination needed** - More expensive than the duplication itself

**The Pattern:** Duplicate once (note it), duplicate twice (watch it), duplicate three times (abstract it).

### The size of the team
In a small codebase owned by a single team. DRY almost always win. In distributed teams there are
hidden costs where the DRY costs larger than repeating yourself. Many services and teams can be cheaper to repeat 
than the duplication to be removed.

### The coordination tax.
Scenario: 2 teams want a similar piece of functionality for their services, but they are in different repos
and owned by different teams.
* DRY engineers would say. This is a shared component. In the surface this sounds right.
* Repeating has a hidden benefit. Both team can move at full speed. No meetings to align. No shared roadmap. No conflicts
* On the other hand, Knowledge doesn't spread and the components can have different behaviours after months -> risky for security components.

The question is what is more expensive? the coordination tax or the drift cost of duplication.

## Scenarios

### Sharing Code Between Services: Library vs Microservice

#### The Scenario
You have a **Payments** service and a **Notifications** service. Both need rate limiting to prevent abuse.

---

#### **Option 1: Shared Library** 📦

**How it works:**
- Create `rate-limiter-lib` repo
- Both services import it as a dependency
- Code runs inside each service

**Pros:**
- ✅ Fast setup
- ✅ No network calls
- ✅ Bug fixes reach everyone when they upgrade
- ✅ Low latency (it's just a function call)

**Cons:**
- ❌ Must use same programming language
- ❌ Dependency conflicts (Service A needs Redis v4, Service B needs v6)
- ❌ Tight coupling - everyone must coordinate upgrades
- ❌ Can't scale independently

**Use when:** Simple logic, same tech stack, performance-critical

---

#### **Option 2: Microservice** 🌐

**How it works:**
- Create `rate-limiter-service` that runs separately
- Both services call it via HTTP/gRPC

**Pros:**
- ✅ Any language can use it
- ✅ No dependency conflicts
- ✅ Scale independently
- ✅ Deploy/update without touching client services

**Cons:**
- ❌ Network latency on every call
- ❌ More operational overhead (monitoring, on-call, deployments)
- ❌ Reliability risk - what if it's down?
- ❌ Higher complexity

**Use when:** Complex domain logic, multi-language environment, needs independent scaling

---

### Sharing Code Within a Service: Inheritance vs Composition

#### The Scenario
Your **Notifications** service sends both Email and SMS. Both need buffering, retries, and batching.

---

#### **Option 1: Inheritance** 🏗️

```python
class BaseNotificationSender:
    def buffer_messages(self): ...
    def retry_failed(self): ...
    def batch_send(self): ...
    def send(self): pass  # Override this

class EmailSender(BaseNotificationSender):
    def send(self): # email-specific logic

class SmsSender(BaseNotificationSender):
    def send(self): # SMS-specific logic
```

**Pros:**
- ✅ DRY - no duplicate code
- ✅ Simple to understand initially

**Cons:**
- ❌ **Rigid** - when SMS needs unbounded buffering but Email doesn't, you're stuck
- ❌ Parent class becomes a dumping ground for special cases
- ❌ Leaks child-specific logic into parent (`if isinstance(SmsSender)...`)

---

#### **Option 2: Composition** 🧩

```python
class EmailSender:
    def __init__(self):
        self.buffer = BoundedBuffer()
        self.retry = ExponentialRetry()
        self.transport = HttpTransport()

class SmsSender:
    def __init__(self):
        self.buffer = UnboundedBuffer()  # Different!
        self.retry = ExponentialRetry()
        self.transport = TwilioTransport()
```

**Pros:**
- ✅ **Flexible** - mix and match components
- ✅ Each sender can diverge independently

**Cons:**
- ❌ More moving parts
- ❌ More code to wire together
- ❌ Harder to trace execution flow

---

## Decision Matrix

| Scenario | Use This | Why |
|----------|----------|-----|
| Same language, simple logic | **Library** | Fast, cheap, no network overhead |
| Multi-language, complex domain | **Microservice** | Clean boundaries, independent evolution |
| Shared behavior won't diverge | **Inheritance** | Simple, less code |
| Children will evolve differently | **Composition** | Flexibility worth the complexity |

**The Pattern:**
- **Shared code = coupling**
- **Duplication = independence**
- Neither is always right - pick based on expected change patterns

---

## References

- [When to Repeat Yourself - Franco Fernando's Newsletter](https://newsletter.francofernando.com/p/when-to-repeat-yourself?ref=dailydev)
