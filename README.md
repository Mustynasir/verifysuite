
# VerifySuite — Identity Verification & API Integration Platform

![PHP](https://img.shields.io/badge/PHP-Backend-777BB4?style=for-the-badge&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-Database-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Frontend-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)
![REST API](https://img.shields.io/badge/REST_API-Integration-02569B?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-In_Development-orange?style=for-the-badge)

## Project Overview

VerifySuite is a web-based identity verification and API
integration platform designed to simplify digital identity
verification, third-party service integration, wallet
management and transaction processing.

The platform combines a responsive user interface, PHP
backend services, MySQL database management and external
REST API integrations.

It is designed to support authorized identity verification
workflows and digital service delivery.

## Project Objectives

- Simplify authorized identity verification workflows.
- Integrate multiple third-party verification services.
- Provide centralized wallet and transaction management.
- Support automated payment processing.
- Provide structured verification reports.
- Implement secure authentication and access controls.
- Deliver a responsive and user-friendly experience.

## Core Modules

### 1. Identity Verification

The platform's verification service scope includes:

- National Identification Number (NIN) verification
- Phone number verification
- Bank Verification Number (BVN) verification
- Tracking ID verification
- Personalisation status checks
- Verification report generation
- Verification history

### 2. Digital Wallet Management

- User wallet balances
- Wallet funding
- Service-based pricing
- Balance validation
- Transaction recording
- Successful-service balance deductions
- Wallet transaction history

### 3. Payment Integration

- Third-party payment gateway integration
- Virtual account funding workflows
- Payment webhook processing
- Webhook signature validation
- Payment transaction recording

### 4. REST API Integration

- JSON-based API requests and responses
- Third-party verification service integration
- Bearer token authentication
- Request validation
- Consent validation
- API error handling
- Verification response processing

### 5. User Dashboard

- Account overview
- Wallet balance
- Verification services
- Transaction history
- Verification reports
- Service pricing
- API documentation

### 6. Administration

Administrative module scope includes:

- User management
- Service pricing management
- Transaction monitoring
- Verification request management
- Service request processing
- Administrative reporting

## Technology Stack

| Component | Technology |
|-----------|------------|
| Backend | PHP |
| Frontend | HTML5, CSS3, JavaScript |
| UI Framework | Bootstrap 5 |
| Database | MySQL |
| Database Access | MySQLi |
| API Architecture | REST |
| Data Format | JSON |
| Authentication | PHP Sessions and Bearer Tokens |
| Payment Processing | Third-party Payment APIs |
| Webhooks | HTTP Webhooks and Signature Validation |
| Deployment | cPanel Shared Hosting |
| Portfolio Version Control | GitHub |

## System Architecture

```mermaid
flowchart TD
    A[Client Dashboard] --> B[PHP Application Backend]
    C[Authorized API Client] --> B
    B --> D[Authentication and Request Validation]
    D --> E[Verification Services]
    D --> F[Wallet and Transaction Services]
    D --> G[Payment Services]
    E --> H[External Verification APIs]
    G --> I[Payment Gateway]
    I --> J[Webhook Handler]
    J --> F
    E --> K[(MySQL Database)]
    F --> K
    J --> K
    E --> L[Verification Reports]
```

## Verification Workflow

```mermaid
flowchart TD
    A[Select Verification Service] --> B[Submit Verification Request]
    B --> C[Validate Request and Consent]
    C --> D[Check Service Price and Wallet Balance]
    D --> E{Sufficient Balance?}
    E -->|No| F[Return Insufficient Balance]
    E -->|Yes| G[Call Verification Provider]
    G --> H{Verification Successful?}
    H -->|No| I[Return Error Without Deduction]
    H -->|Yes| J[Record Verification Result]
    J --> K[Deduct Service Charge]
    K --> L[Record Transaction]
    L --> M[Generate Verification Report]
```

## Payment Workflow

```mermaid
flowchart TD
    A[User Initiates Wallet Funding] --> B[Payment Gateway]
    B --> C[Payment Notification]
    C --> D[Webhook Handler]
    D --> E{Valid Signature?}
    E -->|No| F[Reject Notification]
    E -->|Yes| G[Process Payment Notification]
    G --> H[Update Wallet Balance]
    H --> I[Record Transaction]
```

## Conceptual Database Design

| Entity | Purpose |
|--------|---------|
| Users | User account management |
| Balance | User wallet balances |
| Reports | Verification results and reports |
| Transactions | Financial and service transactions |
| Reserved Accounts | Virtual payment account information |
| Notifications | Application notifications |
| Transaction Watchdog | Transaction monitoring |

The database design above is a simplified representation
of the application's data architecture.

## Security and Privacy

Security-related implementation includes:

- Session-based authentication
- Bearer token authentication
- Server-side request validation
- Consent validation
- Parameterized database queries
- Webhook signature validation
- Access-controlled application endpoints
- Balance validation before service processing

Production security controls require continued testing
and review.

This public repository does not include:

- Production API keys
- Database credentials
- Payment gateway secrets
- Real NIN or BVN records
- Customer identity information
- Confidential transaction records

All public demonstrations will use fictional or
appropriately sanitized data.

## Business Logic

A key business rule is that verification charges should
only be deducted when the external verification provider
returns a successful result.

Failed verification requests should not result in
service-charge deductions.

## Project Status

The platform is under active development and testing.

Development activities include:

- Verification service integration
- Wallet and pricing management
- Payment gateway integration
- Transaction processing
- Verification report generation
- Responsive dashboard development
- Administrative module development

Individual modules may be at different stages of
implementation and testing.


## Application Screenshots

The following screenshots showcase the VerifySuite
application interface and digital service workflows.

Sensitive information has been redacted for privacy.

### 1. Login Interface

A branded authentication interface providing access
to the identity verification workspace.

![Login](screenshots/01-login.png)

### 2. User Registration

Account registration interface with user information
and password requirements.

![Registration](screenshots/02-registration.png)

### 3. User Dashboard

Centralized workspace displaying wallet information,
transaction summaries, service shortcuts and activity
statistics.

![Dashboard](screenshots/03-user-dashboard.png)

### 4. NIN Verification

Identity verification interface featuring service
selection, pricing and request summaries.

![NIN Verification](screenshots/04-nin-verification.png)

### 5. BVN Verification

Dedicated interface for authorized Bank Verification
Number verification requests.

![BVN Verification](screenshots/05-bvn-verification.png)

### 6. Phone Number Verification

Phone verification interface with slip selection
and service pricing.

![Phone Verification](screenshots/06-phone-verification.png)

### 7. NIN Personalisation

Tracking ID submission interface with authorization
confirmation and request summaries.

![Personalisation](screenshots/07-personalisation.png)

### 8. Wallet Funding

Wallet funding interface supporting virtual account
and manual bank transfer workflows.

![Wallet Funding](screenshots/08-wallet-funding.png)

### 9. Transaction History

Transaction management interface featuring status
summaries, search, filtering, pagination and CSV export
controls.

![Transaction History](screenshots/10-transaction-history.png)

### 10. Verification History

Verification records interface featuring service
filters, status summaries and report access controls.

![Verification History](screenshots/11-verification-history.png)

---

Additional screenshots covering API documentation,
service pricing and administrative modules will be
added as the portfolio documentation is expanded.


## Installation

Installation instructions will be provided when a
sanitized demonstration version is available.

Production credentials and external service access
are not included in this repository.

## Developer

**Mustapha Muhammad Nasir**

Software Developer | Backend Developer | API Integration

B.Sc. Computer Science

Technical skills:

- PHP and MySQL
- JavaScript
- REST API Integration
- Payment Gateway Integration
- Database Design
- Web Application Deployment
- Technical Support

GitHub: https://github.com/Mustynasir

## Repository Purpose

This repository showcases practical experience in
backend development, REST API integration, payment
processing, database design and digital service
platform development.

---

*Building practical, reliable and secure digital solutions.*
