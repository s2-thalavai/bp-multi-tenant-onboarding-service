# bp-multi-tenant-onboarding-service

The P2P EE/ BP Onboarding Service (Procure-to-Pay External Entity / Business Partner Onboarding) is a microservice responsible for onboarding suppliers into the procurement platform.

**Business Partner**  can include:

-   Suppliers
    
-   Vendors
    
-   Contractors
    
-   Partners
    
-   Service Providers
    
-   Manufacturers
    
-   Distributors
    

It manages:

-   Business Partner registration
    
-   Validation of Business Partner information
    
-   Duplicate detection
    
-   Persistence of Business Partner data
    
-   Exposing onboarding APIs to external systems or UI
    

This service is built using  **Hybrid (Clean + Hexgonal) Architecture**  to ensure high maintainability, modularity, and flexibility across future enhancements, technology changes, and enterprise integrations.


Business Partner On-boarding Service using

| Layer         | Technology          |
| ------------- | ------------------- |
| Runtime       | Node.js 22          |
| Language      | TypeScript          |
| Framework     | Express.js          |
| Architecture  | Clean + Hexagonal   |
| DB            | PostgreSQL          |
| ORM           | Type ORM            |
| Multi-tenant  | DB per tenant       |
| Messaging     | Kafka               |
| Cache         | Redis               |
| Workflow      | Temporal            |
| Auth          | OAuth2 + JWT        |
| Docs          | OpenAPI             |
| Observability | OpenTelemetry stack |
| Infra         | Docker + Kubernetes |

## Complete Enterprise Folder Structure

```
src/
│
├── domain/
│   ├── entities/
│   │    ├── BusinessPartner.ts
│   │    ├── BusinessPartnerStatus.ts
│   │    └── index.ts
│   │
│   ├── value-objects/
│   │    ├── Email.ts
│   │    ├── TaxId.ts
│   │    ├── CountryCode.ts
│   │    └── index.ts
│   │
│   ├── repositories/
│   │    └── BusinessPartnerRepository.ts
│   │
│   ├── services/
│   │    ├── DuplicateDetectionService.ts
│   │    └── BusinessPartnerDomainService.ts
│   │
│   ├── events/
│   │    ├── BusinessPartnerRegisteredEvent.ts
│   │    └── index.ts
│   │
│   └── exceptions/
│        ├── DuplicateBusinessPartnerError.ts
│        ├── InvalidEmailError.ts
│        └── DomainError.ts
│
├── application/
│   ├── use-cases/
│   │    ├── register-business-partner/
│   │    │    ├── RegisterBusinessPartnerUseCase.ts
│   │    │    ├── RegisterBusinessPartnerCommand.ts
│   │    │    └── index.ts
│   │    │
│   │    ├── approve-business-partner/
│   │    │    ├── ApproveBusinessPartnerUseCase.ts
│   │    │    └── index.ts
│   │
│   ├── dto/
│   │    ├── RegisterBusinessPartnerRequestDto.ts
│   │    ├── BusinessPartnerResponseDto.ts
│   │    └── index.ts
│   │
│   ├── mappers/
│   │    ├── BusinessPartnerMapper.ts
│   │    └── index.ts
│   │
│   └── ports/
│        ├── inbound/
│        │    └── BusinessPartnerOnboardingPort.ts
│        │
│        └── outbound/
│             ├── EventPublisherPort.ts
│             ├── RiskAssessmentPort.ts
│             └── TaxValidationPort.ts
│
├── infrastructure/
│   ├── database/
│   │    ├── mongo/
│   │    │    ├── MongoConnection.ts
│   │    │    ├── schemas/
│   │    │    │    └── BusinessPartnerSchema.ts
│   │    │    └── migrations/
│   │    │
│   │    └── indexes/
│   │         └── businessPartnerIndexes.ts
│   │
│   ├── repositories/
│   │    └── MongoBusinessPartnerRepository.ts
│   │
│   ├── messaging/
│   │    ├── kafka/
│   │    │    ├── KafkaProducer.ts
│   │    │    └── BusinessPartnerEventPublisher.ts
│   │    │
│   │    └── azure-service-bus/
│   │
│   ├── external/
│   │    ├── tax/
│   │    │    └── TaxValidationApiClient.ts
│   │    │
│   │    ├── risk/
│   │    │    └── RiskAssessmentClient.ts
│   │
│   └── logging/
│        └── WinstonLogger.ts
│
├── interfaces/
│   ├── http/
│   │    ├── controllers/
│   │    │    └── BusinessPartnerController.ts
│   │    │
│   │    ├── routes/
│   │    │    └── businessPartnerRoutes.ts
│   │    │
│   │    ├── middlewares/
│   │    │    ├── errorHandler.ts
│   │    │    ├── requestLogger.ts
│   │    │    └── authMiddleware.ts
│   │    │
│   │    └── validators/
│   │         └── registerBusinessPartnerValidator.ts
│   │
│   └── graphql/ (optional future)
│
├── shared/
│   ├── constants/
│   │    └── BusinessPartnerTypes.ts
│   │
│   ├── utils/
│   │    ├── uuid.ts
│   │    └── date.ts
│   │
│   └── types/
│
├── config/
│   ├── env.ts
│   ├── database.ts
│   ├── kafka.ts
│   └── app.ts
│
├── tests/
│   ├── unit/
│   │    ├── domain/
│   │    └── application/
│   │
│   └── integration/
│
└── main.ts

```
