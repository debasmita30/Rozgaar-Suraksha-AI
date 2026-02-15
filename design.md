# Technical Design Document  
# Rozgaar Suraksha AI

**Version:** 1.0  
**Date:** February 15, 2026  

---

## 1. High-Level Architecture

Rozgaar Suraksha AI follows a modular, service-oriented architecture designed for scalability, reliability, and security.

### Architecture Layers

1. Client Layer  
   - Web Application  
   - Mobile Application  
   - Browser Extension  
   - External API Clients  

2. API Gateway  
   - Authentication  
   - Rate Limiting  
   - Request Routing  
   - Load Balancing  

3. Core Services Layer  
   - Verification Services  
   - Risk Scoring Engine  
   - User & Reporting Service  

4. AI/ML Processing Layer  
   - NLP Scam Detection Model  
   - Document OCR & Forgery Detection  
   - Salary Anomaly Detection  
   - Location Risk Classification  

5. Data Layer  
   - PostgreSQL (Structured Data)  
   - Redis (Caching)  
   - Object Storage (Document Files)  

6. External Integrations  
   - MCA Registry APIs  
   - GST Verification APIs  
   - Domain WHOIS Services  
   - Email Authentication Checks (SPF/DKIM/DMARC)  
   - Geolocation APIs  

---

## 2. System Components

### 2.1 Verification Service

Responsible for:

- Company registry validation  
- Domain authenticity verification  
- Offer letter document validation  
- Interview location verification  

Each verification request produces structured risk indicators.

---

### 2.2 Risk Scoring Engine

The Risk Scoring Engine aggregates multiple risk signals into a unified Scam Risk Score.

#### Scoring Model

- Registry Verification Score  
- Domain Authenticity Score  
- Document Authenticity Score  
- Salary Deviation Score  
- Location Risk Score  
- User Report Influence Score  

A weighted scoring model combines signals into a 0–100 risk value.

Adaptive weighting logic allows updates based on evolving fraud patterns.

---

### 2.3 User Service

Handles:

- User registration and authentication  
- Fraud report submissions  
- Notification management  
- Trust badge display logic  

---

## 3. Data Flow

1. User submits job verification request.
2. API Gateway authenticates request.
3. Verification Service triggers:
   - Registry checks
   - Domain analysis
   - OCR processing (if document uploaded)
   - Location analysis
4. AI modules compute risk signals.
5. Risk Scoring Engine aggregates signals.
6. Final Scam Risk Score generated.
7. Response returned with score breakdown and recommendations.

---

## 4. AI Model Architecture

### 4.1 NLP Scam Detection Model

- Input: Job description text
- Technique: Transformer-based text classification
- Output: Probability of scam pattern

Detects:
- Urgency manipulation
- Unrealistic promises
- Fee demands
- Generic descriptions

---

### 4.2 Offer Letter OCR & Forgery Detection

- OCR extracts structured content
- Feature analysis detects:
  - Inconsistent logos
  - Signature anomalies
  - Template repetition
  - Formatting irregularities

Forgery detection model trained on known scam templates.

---

### 4.3 Salary Anomaly Detection

- Maintains salary distribution datasets
- Uses statistical outlier detection
- Flags deviations beyond defined thresholds

---

### 4.4 Location Risk Classification

- Compares interview address to company registry
- Classifies property type
- Evaluates safety signals and past fraud reports

---

## 5. Database Design

### 5.1 Core Tables

- Users  
- Companies  
- Job_Verifications  
- Fraud_Reports  
- Trust_Badges  
- Risk_Score_History  

### 5.2 Document Storage

Offer letters stored securely in object storage with encrypted references.

---

## 6. API Design

### 6.1 Verification Endpoint

POST /api/v1/verify

Input:
- Job description
- Offer letter file (optional)
- Recruiter email
- Interview address

Output:
- Scam Risk Score
- Risk category
- Detailed breakdown
- Safety recommendations

---

### 6.2 Report Endpoint

POST /api/v1/report

Allows users to submit fraud reports.

---

## 7. Security Architecture

- TLS encryption for all communications
- AES-based encryption for stored documents
- Role-based access control
- Audit logging for all verification actions
- Rate limiting to prevent abuse
- Input validation to prevent injection attacks

---

## 8. Scalability Design

- Stateless API services for horizontal scaling
- Load balancer distributes traffic
- Caching frequently requested verification results
- Asynchronous processing for OCR and heavy tasks
- Message queue for background tasks

---

## 9. Deployment Architecture

Cloud-based deployment:

- Containerized services (Docker)
- Orchestrated using Kubernetes
- Auto-scaling enabled
- Continuous integration and deployment pipeline

---

## 10. Reliability & Monitoring

- Health checks for all services
- Centralized logging
- Error tracking system
- Real-time monitoring dashboards
- Automated alerting for service failures

---

## 11. Trust Badge Workflow

1. Company applies for verification.
2. Multi-factor validation performed.
3. Fraud history evaluated.
4. Trust Badge issued with validity period.
5. Periodic re-verification scheduled.

---

## 12. Future Architecture Enhancements

- Browser extension for instant job verification
- Public fraud intelligence dashboard
- Integration with employment portals
- Predictive fraud modeling engine

---

**End of Document**
