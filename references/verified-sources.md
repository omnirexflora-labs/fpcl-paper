# Verified Sources

Accessed date for web sources: 2026-05-28 unless otherwise noted.

This file records sources that are allowed for manuscript use. A source being
listed here does not mean every claim about that area is supported; each entry
states the exact claim it can support.

## Payment Intents And Idempotency

### Stripe Payment Intents API

- Title: The Payment Intents API
- Organization: Stripe
- Year: continuously maintained documentation; accessed 2026
- URL: https://docs.stripe.com/payments/payment-intents
- Source type: official product documentation
- Supports:
  - Stripe's Payment Intents API models payment progress with lifecycle status
    and additional authentication steps.
  - Stripe's payment-intent abstraction is useful related work for explicit
    payment state, but does not by itself define buyer-side agent authority
    control.
- Limitations:
  - This is product documentation, not a scientific proof.
  - Use only for related-work context around payment-intent abstractions.

### Stripe Idempotent Requests

- Title: Idempotent requests
- Organization: Stripe
- Year: continuously maintained documentation; accessed 2026
- URL: https://docs.stripe.com/api/idempotent_requests
- Source type: official API documentation
- Supports:
  - Stripe's API uses idempotency keys to bind retries to an operation identity.
  - Stripe treats reuse of an idempotency key with different parameters as an
    error to prevent accidental misuse.
- Limitations:
  - This supports retry-identity related work, not exactly-once external
    payment effects for OmniClaw.

## Machine Payment Protocols

### x402 HTTP 402 Documentation

- Title: HTTP 402
- Organization: x402 documentation
- Year: continuously maintained documentation; accessed 2026
- URL: https://docs.x402.org/core-concepts/http-402
- Source type: official protocol documentation
- Supports:
  - x402 uses HTTP 402 responses to communicate payment requirements to clients
    or agents.
  - HTTP payment requirements can include amount, currency, destination, and
    data needed for programmatic payment.
- Limitations:
  - This supports protocol context only. It does not prove OmniClaw's
    implementation behavior.

### Circle Gateway Documentation

- Title: Circle Gateway
- Organization: Circle
- Year: continuously maintained documentation; accessed 2026
- URL: https://developers.circle.com/gateway
- Source type: official product/protocol documentation
- Supports:
  - Circle Gateway exposes a unified USDC balance across multiple blockchains.
  - Gateway is relevant context for buyer-side Gateway-backed x402 routing and
    balance-source discussion.
- Limitations:
  - This supports external rail context only, not OmniClaw safety claims.

### Agentic Payment Protocol

- Title: Agentic Payment Protocol (AP2), v0.2
- Organization: Agent Payments Protocol project
- Year: 2025
- URL: https://ap2-protocol.org/ap2/specification/
- Source type: official protocol specification
- Supports:
  - Agentic payments are an active protocol area with explicit authorization,
    role responsibilities, mandate, receipt, and verification artifacts.
  - AP2 is related work, not the contribution of this paper.
- Limitations:
  - Do not use AP2 to imply OmniClaw implements AP2.
  - Cite only as related work on agent payment authorization protocols.

### A402

- Title: A402: Binding Cryptocurrency Payments to Service Execution for
  Agentic Commerce
- Authors: Yue Li, Lei Wang, Kaixuan Wang, Zhiqiang Yang, Ke Wang, Zhi Guan,
  Jianbo Gao
- Year: 2026
- URL: https://arxiv.org/abs/2603.01179
- Accessed: 2026-05-30
- Source type: arXiv preprint
- Supports:
  - A402 is related work on binding cryptocurrency payments to service
    execution for agentic commerce.
  - A402's focus is payment-to-execution binding and recipient-side atomicity,
    which is complementary to buyer-side policy control.
- Limitations:
  - Use only as related work. It is not evidence for OmniClaw's artifact
    behavior.
  - Do not use it to imply OmniClaw implements A402 or TEE-assisted adaptor
    signatures.

## Agent Identity And Trust

### ERC-8004: Trustless Agents

- Title: ERC-8004: Trustless Agents
- Authors: Marco De Rossi, Davide Crapis, Jordan Ellis, Erik Reppel
- Year: 2025
- Status: Draft
- URL: https://eips.ethereum.org/EIPS/eip-8004
- Source type: Ethereum Improvement Proposal
- Supports:
  - Agent identity, reputation, and validation registries are emerging protocol
    mechanisms for agent discovery and trust.
  - ERC-8004 explicitly treats payments as orthogonal to the trust protocol,
    making it useful context for separating trust signals from payment control.
- Limitations:
  - It does not provide buyer-side policy enforcement by itself.
  - Do not use it as proof of identity truth or universal trustworthiness.

### Secure Autonomous Agent Payments

- Title: Secure Autonomous Agent Payments: Verifying Authenticity and Intent in
  a Trustless Environment
- Author: Vivek Acharya
- Year: 2025
- URL: https://arxiv.org/abs/2511.15712
- Accessed: 2026-05-30
- Source type: arXiv preprint
- Supports:
  - Secure autonomous-agent payments are active related work involving agent
    identity, authorization, and intent verification.
  - The paper is relevant for distinguishing identity/delegation verification
    from buyer-side policy control before execution.
- Limitations:
  - Use only as related work. It is not evidence for OmniClaw's guarantees.
  - Do not present it as peer-reviewed unless independently verified.

## Capability Security And Least Authority

### Lampson, Protection

- Title: Protection
- Author: Butler W. Lampson
- Year: 1974
- Venue: ACM SIGOPS Operating Systems Review, 8(1), 18-24
- DOI: 10.1145/775265.775268
- Source type: canonical systems security paper
- Supports:
  - Historical context for protection and authority control in systems.
  - Useful related work for framing payment execution as controlled authority.
- Limitations:
  - Use as systems-security context, not artifact evidence.

### Dennis And Van Horn, Programming Semantics

- Title: Programming Semantics for Multiprogrammed Computations
- Authors: Jack B. Dennis and Earl C. Van Horn
- Year: 1966
- Venue: Communications of the ACM, 9(3), 143-155
- DOI: 10.1145/365230.365252
- Source type: foundational capability/security systems paper
- Supports:
  - Capability-oriented context for controlled access to computational objects.
  - Useful for explaining why authority should be mediated and scoped.
- Limitations:
  - OmniClaw is not a capability operating system.

### Anderson, Computer Security Technology Planning Study

- Title: Computer Security Technology Planning Study
- Author: James P. Anderson
- Year: 1972
- Report: ESD-TR-73-51
- URL: https://csrc.nist.gov/csrc/media/publications/conference-paper/1998/10/08/proceedings-of-the-21st-nissc-1998/documents/early-cs-papers/ande72a.pdf
- Source type: foundational computer-security report
- Supports:
  - Reference-monitor context for trusted mediation of sensitive operations.
  - Useful analogy for FPCL as a narrow buyer-side mediation layer.
- Limitations:
  - FPCL is not a general OS security kernel or full reference monitor.

### Saltzer And Schroeder, Protection Of Information In Computer Systems

- Title: The Protection of Information in Computer Systems
- Authors: Jerome H. Saltzer and Michael D. Schroeder
- Year: 1975
- Venue: Proceedings of the IEEE, 63(9), 1278-1308
- DOI: 10.1109/PROC.1975.9939
- Source type: canonical security paper
- Supports:
  - Least privilege and complete mediation as security design principles.
  - The paper's separation of agent request authority from payment-execution
    authority.
- Limitations:
  - Use as security-design foundation, not as proof of OmniClaw behavior.

## Distributed Transactions And Concurrency Control

### Kung And Robinson, Optimistic Concurrency Control

- Title: On Optimistic Methods for Concurrency Control
- Authors: H. T. Kung and John T. Robinson
- Year: 1981
- Venue: ACM Transactions on Database Systems, 6(2), 213-226
- DOI: 10.1145/319566.319567
- Source type: canonical database concurrency paper
- Supports:
  - Concurrency-control literature treats concurrent access and conflict
    handling as explicit correctness concerns.
  - Useful related work for why reservation and atomic update assumptions matter.
- Limitations:
  - OmniClaw's reservation design is not an implementation of this paper's
    specific optimistic protocol.

### Weihl, Commutativity-Based Concurrency Control

- Title: Commutativity-Based Concurrency Control for Abstract Data Types
- Author: William E. Weihl
- Year: 1988
- Venue: IEEE Transactions on Computers, 37(12), 1488-1505
- DOI: 10.1109/12.9728
- Source type: peer-reviewed concurrency-control paper
- Supports:
  - Concurrency control can use operation semantics on typed shared objects.
  - Useful context for treating budget reservation as a correctness problem
    over shared state, not only an application policy check.
- Limitations:
  - OmniClaw does not implement Weihl's protocol.

## Auditability

### Schneier And Kelsey, Secure Audit Logs

- Title: Secure Audit Logs to Support Computer Forensics
- Authors: Bruce Schneier and John Kelsey
- Year: 1999
- Venue: ACM Transactions on Information and System Security, 2(2), 159-176
- DOI: 10.1145/317087.317089
- URL: https://www.schneier.com/academic/archives/1999/05/secure_audit_logs_to.html
- Source type: peer-reviewed security paper / author-hosted metadata
- Supports:
  - Secure logging and tamper-resistant audit records are established research
    areas.
  - Useful for explaining why OmniClaw's local hash-chain verification should
    not be overclaimed as independent tamper-evident audit.
- Limitations:
  - Current OmniClaw evidence is audit reconstruction plus local tamper
    detection, not the full secure-log properties studied by Schneier and
    Kelsey.

## Agent Tool-Use Safety

### OWASP Top 10 For Large Language Model Applications

- Title: OWASP Top 10 for Large Language Model Applications
- Organization: OWASP GenAI Security Project
- Year: 2025
- URL: https://genai.owasp.org/llm-top-10/
- Source type: security guidance from OWASP
- Supports:
  - Prompt injection and agentic/LLM application risks are recognized security
    concerns.
  - Useful for threat-model motivation around compromised agent runtime and
    excessive or unsafe tool authority.
- Limitations:
  - It is guidance, not artifact-specific evidence.

### Whispers Of Wealth

- Title: Whispers of Wealth: Red-Teaming Google's Agent Payments Protocol via
  Prompt Injection
- Authors: Tanusree Debi, Wentian Zhu, Pranjol Sen Gupta
- Year: 2026
- URL: https://arxiv.org/abs/2601.22569
- Accessed: 2026-05-30
- Source type: arXiv preprint
- Supports:
  - Prompt-injection risk in agent payment protocols is an active related-work
    concern.
  - The paper motivates treating the agent runtime as not fully trusted in
    payment workflows.
- Limitations:
  - Use only as related work and threat-model motivation.
  - Do not use it as evidence about OmniClaw or as a proof of AP2's security
    properties in general.

### Ruan et al., ToolEmu

- Title: Identifying the Risks of LM Agents with an LM-Emulated Sandbox
- Authors: Yangjun Ruan, Honghua Dong, Andrew Wang, Silviu Pitis, Yongchao Zhou,
  Jimmy Ba, Yann Dubois, Chris J. Maddison, Tatsunori Hashimoto
- Year: 2024
- Venue: International Conference on Learning Representations
- URL: https://arxiv.org/abs/2309.15817
- Source type: peer-reviewed agent-risk evaluation paper
- Supports:
  - Tool-using language-model agents can fail in high-stakes tasks, including
    scenarios with financial-loss consequences.
  - Useful motivation for controlling payment tools outside the prompt/runtime.
- Limitations:
  - It is agent-risk evidence, not direct evidence for OmniClaw's guarantees.

## Implementation Artifacts

### OmniClaw CLI Skill

- Title: OmniClaw CLI Skill
- Author: Abiola Adeshina
- Year: 2026
- URL: https://clawhub.ai/abiorh001/omniclaw
- Accessed: 2026-05-30
- Source type: public agent-facing skill listing
- Supports:
  - The published skill presents an agent-facing OmniClaw CLI surface.
  - The skill listing is operational evidence for separating the agent-facing
    payment command from policy, wallet, and Financial Policy Engine
    administration.
- Limitations:
  - Use as implementation/artifact context, not as standalone scientific proof.
  - Do not use it to expand claims beyond the tested OmniClaw artifact and
    benchmark evidence.
