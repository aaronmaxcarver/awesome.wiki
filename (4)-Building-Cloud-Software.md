## Werner Vogel's Guidelines (building cloud software)

### Internet Technology Architecture
* Use late binding
* Put everything in logs
* Don't think in single failures
* Architect with cost in mind
* Protecting your customer is the first priority
* In production, deploy to at least 2 AZS
* Build, test, integrate, and deploy continuously
* Entir non sunt mulitpilcanda prakter necessitiatem (Occam's Razor)
* Don't treat failure as an exception
* Integrate security into your application from the ground up
* Automate your application and processes; let business levers control the system
* Assume nothing
* Inspect the whole distribution
* Instrument everything, all the time
* Decompose into small, loosely coupled, stateless building blocks

### 6 rules for building APIs
1. APIs are forever
2. Never break backward compatibility
3. Work backwards from the customer use case
4. Create APIs with explicit and well-documented failure modes
5. Create APIs that are self-describing and have a clear, specific purpose
6. Avoid leaking implementation details at all costs (customers will build on this information, creating stickiness)