# Architecture Specification: oenexa-security

> **Domain:** Platform  
> **Status:** APPROVED & ACTIVE  
> **Classification:** Enterprise Architecture Baseline  

## 1. Domain Purpose & Responsibilities
Enterprise security policies, HashiCorp Vault configurations, Open Policy Agent (OPA) rules, SOC 2 compliance frameworks, and GDPR control definitions

## 2. Architectural Boundaries & Invariants
- **Single Responsibility:** oenexa-security manages exclusively its bounded context.
- **Data Sovereignty:** Exclusively owns its datastore (db_oenexa_security). Zero cross-service database access.
- **Inter-service Communication:** Strictly via REST/gRPC synchronous APIs or CloudEvents asynchronous message bus.
- **Secret Management:** Dynamically fetched via Vault; zero static credentials.

## 3. Component Architecture & Data Flow
```mermaid
flowchart LR
    Client["Client / API Gateway"] -->|"REST / gRPC"| Service["oenexa-security"]
    Service -->|"Read/Write"| DB[("Private Datastore")]
    Service -->|"CloudEvents"| Kafka["Kafka / NATS Event Bus"]
```
