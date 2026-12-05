# Davi Simplicio

I'm a Systems Analysis and Development student at PUCRS, based in Florianópolis, Brazil. I'm early in my career and I'm looking for backend and automation roles where I can learn from experienced engineers and ship useful work.

## What I like to build

Small systems that solve a real operational problem and are easy to check. Most of my projects use Python and SQL, run on synthetic data and come with tests. I care about the business rules behind a system and how its parts fit together, and I am going deep on SQL. When a system is not sure about something, it hands the decision to a person instead of guessing.

## What I work with

* Languages: Python, SQL and Java, and I am studying TypeScript
* Data: SQLite, PostgreSQL
* Backend: FastAPI, Spring Boot (learning), REST APIs, webhooks, retries and idempotency
* Quality: pytest, JUnit, GitHub Actions
* Tools: Git, Ollama for local language models

## Good places to start

* [service-intake-router](https://github.com/DaviSimplicio/service-intake-router) routes service enquiries to a simulated CRM with duplicate detection and retries
* [calendar-booking-bridge](https://github.com/DaviSimplicio/calendar-booking-bridge) books appointments with time zone checks and calendar retries
* [document-review-queue](https://github.com/DaviSimplicio/document-review-queue) reads invoice fields from PDFs and sends uncertain results to a person
* [operations-approval-gateway](https://github.com/DaviSimplicio/operations-approval-gateway) turns text requests into actions that need human approval
* [payment-event-ledger](https://github.com/DaviSimplicio/payment-event-ledger) checks Stripe webhook signatures and reconciles invoice payments
* [workflow-health-monitor](https://github.com/DaviSimplicio/workflow-health-monitor) alerts when an automation stops and when it recovers

## Java practice

* [reserva-estoque](https://github.com/DaviSimplicio/reserva-estoque) stock reservation with JDBC, concurrency control and JUnit tests
* [api-chamados](https://github.com/DaviSimplicio/api-chamados) support ticket API with Spring Boot and a state machine

## How I work

I start by understanding the business process before I write code. I map how the work flows, where the limits are, who does each step, and what the people involved really expect from the system. Then I write the rules down, build, and check the result with tests and by reading the output.

I think about scale and design from the start, so the solution fits what the business needs today and can grow without a rewrite.

Following the flow also shows me where a system can be misused or attacked. I look at who can reach each step, how requests are authenticated, how secrets are handled, and where a second factor such as a one time code makes sense. This is an area I am still learning. In my projects I already verify webhook signatures and keep humans in the loop for sensitive actions.

## Contact

* LinkedIn: [davilssimplicio](https://www.linkedin.com/in/davilssimplicio/)
* Email: davisimplicio12@gmail.com
* HEI Studio, my studio (in Portuguese): [heistudio.tech](https://heistudio.tech)

