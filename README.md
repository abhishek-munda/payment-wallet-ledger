# payment-wallet-ledger
A payment and wallet ledger is a permanent, real-time record-keeping system that tracks every movement of money across payment flows and digital wallets, acting as the single source of truth for account balances.
Instead of just storing a static balance number, it logs every top-up, transfer, fee, hold, and payout—typically using double-entry accounting (matching debits and credits) so balances can always be verified and reconciled.

#System Architecture Blueprint
[ Client / Postman ]
         │  (HTTPS + Authorization: Bearer <JWT> + X-Idempotency-Key)
         ▼
┌───────────────────────────────────────────────────────────────────┐
│  wallet-service (Spring Boot 3, Java 17/21, Port 8081)            │
│                                                                   │
│  1. Spring Security FilterChain (JWT Validation)                  │
│  2. DispatcherServlet ──► WalletController (@Valid DTOs)          │
│  3. Idempotency Check ──► [ Redis Cache ] (TTL: 24h)              │
│  4. WalletService (@Transactional + Pessimistic/Optimistic Lock)  │
│  5. Spring Data JPA ────► [ MySQL 8.0 ] (accounts, transactions)  │
│  6. Outbox / Event Pub ─► [ Apache Kafka ] (topic: wallet.events) │
└───────────────────────────────────────────────────────────────────┘
         │                                           │
         │ (Sync REST + Resilience4j)                │ (Async Event)
         ▼                                           ▼
┌──────────────────────────┐        ┌───────────────────────────────┐
│  fraud-check-service     │        │  ledger-audit-service         │
│  (Mock/Stub or Service 3)│        │  (Spring Boot, Port 8082)     │
│  - Circuit Breaker       │        │  - Kafka Consumer Group       │
│  - Timeout & Fallback    │        │  - Idempotent Event Dedup     │
└──────────────────────────┘        │  - Immutable Double-Entry Log │
                                    └───────────────────────────────┘
