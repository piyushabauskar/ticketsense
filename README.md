## 1. Problem Statement

### Background

Kartly is an online shopping platform that receives approximately **5,000 order-related customer messages every day**. These messages typically involve order tracking, cancellations, refunds, refund status, and other order-related queries.

Currently, handling these requests requires significant manual effort. With an average handling time of 3 minutes per ticket, the order desk spends approximately **250 agent-hours every day** resolving customer queries.

To reduce this operational overhead, Kartly needs an intelligent ticket-handling system that can understand customer intent, resolve routine requests automatically, and escalate complex or uncertain cases to human agents.

### Challenges

Existing automation approaches have proven insufficient for handling customer requests reliably.

- **Understanding customer intent:** Keyword-based classification fails to understand context, negation, and variations in natural language. For example, "I do NOT want a refund" could incorrectly be classified as a refund request.
- **Policy compliance:** Automated responses must follow Kartly's business rules. A chatbot should never approve or promise a refund unless the request satisfies the company's refund policy.
- **Data accuracy and verification:** Responses must be backed by actual order records. The system must not invent order statuses, refund amounts, cancellation confirmations, or transaction details.
- **Safe automation:** Not every request should be handled automatically. Ambiguous requests, unsupported intents, missing records, and policy exceptions must be escalated to human agents.
- **System reliability:** The service must operate within free-tier infrastructure constraints while handling API failures, timeouts, retries, and concurrent requests without crashing.

### Proposed Solution: TicketSense

TicketSense is an LLM-powered ticket classification and resolution service that acts as an intelligent layer between Kartly's customers and its order desk.

It combines language understanding, tool-based execution, policy enforcement, and record verification to automate routine customer support operations safely.

The system follows a controlled processing pipeline:

1. **Intent Classification:** An LLM analyzes the incoming customer message and classifies it into one of Kartly's 12 predefined order-desk intents or `OTHER`. Unlike keyword matching, classification considers the actual meaning and context of the message, including negation and variations in customer language.

2. **Policy-Aware Resolution:** For supported routine intents such as order tracking, cancellation, refund requests, and refund status, a tool-using agent determines the appropriate action based on Kartly's written business policies. It retrieves the necessary information and executes only the actions permitted by those policies.

3. **Record Verification:** Before generating a customer-facing response, TicketSense verifies relevant information against Kartly's order and transaction records. Any amount, order status, cancellation, or refund confirmation must be supported by actual tool results. If verification fails or the required information is unavailable, the system does not make assumptions.

4. **Human Escalation:** Tickets involving `OTHER` intents, ambiguous requests, policy violations, unavailable records, or failed verification are routed to a human agent. This ensures that automation never overrides business rules or makes unsupported commitments.

5. **Fault-Tolerant Execution:** The service incorporates request timeouts, controlled retries, capped parallel execution, and safe fallback responses. Failures in LLM calls or external tools should result in controlled escalation rather than application crashes.

6. **API-Based Service:** TicketSense exposes a `POST /tickets` endpoint for processing incoming customer messages and a `GET /healthz` endpoint for health monitoring. Automated tests validate the core classification, resolution, verification, and failure-handling workflows.

### Expected Outcome

TicketSense aims to reduce the manual workload of Kartly's order desk by automating repetitive and policy-approved customer requests while preserving human oversight for uncertain or sensitive cases.

The primary objective is not to automate every ticket at any cost, but to **automate only what can be understood, authorized, and verified.**

**Golden Rule: Never share unverified information and never break company policy. When in doubt, escalate to a human.**