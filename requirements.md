# Product Requirements Document  
# Rozgaar Suraksha AI

**Version:** 1.0  
**Date:** February 15, 2026  
**Status:** Final  

---

## 1. Overview

Rozgaar Suraksha AI is a multi-layer employment verification and scam detection system designed to protect job seekers in India from fraudulent job offers, fake walk-in interviews, salary trap schemes, and recruiter impersonation.

The platform evaluates job postings, offer letters, recruiter emails, and interview locations using structured validation mechanisms and AI-based risk assessment models. The system generates a composite Scam Risk Score to help users make informed and safe decisions before engaging with an employer.

---

## 2. Problem Statement

Employment fraud in India is increasing across digital platforms. Fraudsters exploit job seekers using:

- Fake companies and fabricated offer letters
- Email and domain spoofing
- Unrealistic salary offers
- Fraudulent walk-in interviews
- Unsafe interview locations
- Upfront payment demands

Women, students, and candidates from Tier-2/Tier-3 regions are disproportionately targeted through high-paying bait advertisements and isolated interview venues.

There is currently no unified, accessible system that verifies job authenticity before a candidate takes action.

---

## 3. Objectives

### 3.1 Primary Objectives

- Provide real-time verification of job offers and recruiters
- Detect employment scam patterns using automated analysis
- Generate a Scam Risk Score (0–100)
- Reduce fraud exposure among vulnerable job seekers
- Improve transparency in India’s employment ecosystem

### 3.2 Secondary Objectives

- Establish a Verified Employer Trust Badge system
- Enable universities and placement cells to pre-screen employers
- Build a structured fraud reporting mechanism
- Support policy enforcement through aggregated fraud insights

---

## 4. Target Users

### 4.1 Primary Users

1. Students and fresh graduates  
2. Women job seekers  
3. Rural and Tier-2/Tier-3 candidates  

### 4.2 Secondary Users

4. Universities and placement cells  
5. Government employment monitoring bodies  
6. Legitimate employers seeking verification credibility  

---

## 5. Functional Requirements

### 5.1 Company Registry Verification

- The system shall validate company existence using official registry data.
- The system shall verify incorporation status, registration age, and compliance indicators.
- The system shall flag unregistered or recently registered entities as higher risk.
- The system shall maintain a blacklist of reported fraudulent entities.

---

### 5.2 Offer Letter Verification

- The system shall accept uploaded offer letter documents (PDF/Image).
- The system shall extract structured information using OCR.
- The system shall validate:
  - Company name consistency
  - Logo authenticity indicators
  - Signature placement anomalies
  - Formatting inconsistencies
- The system shall cross-check extracted data with registry records.
- The system shall detect repeated scam templates using pattern analysis.

---

### 5.3 Email & Domain Authenticity Detection

- The system shall validate recruiter email domains.
- The system shall check domain registration age.
- The system shall detect typosquatting and homograph patterns.
- The system shall validate SPF, DKIM, and DMARC records.
- The system shall flag mismatched sender identity claims.

---

### 5.4 Salary Anomaly Detection

- The system shall maintain salary benchmarks by role, experience, and region.
- The system shall flag statistical outliers in salary offers.
- The system shall detect unrealistic compensation for entry-level roles.
- The system shall identify "no experience, high pay" risk patterns.

---

### 5.5 Walk-in Interview Scam Detection

- The system shall verify walk-in announcements against official company sources.
- The system shall detect mass recruitment bait patterns.
- The system shall flag immediate joining and urgency manipulation tactics.
- The system shall detect upfront fee requirements.

---

### 5.6 Interview Location Risk Analysis

- The system shall validate interview addresses against registered company addresses.
- The system shall classify property type (commercial vs residential).
- The system shall flag isolated or high-risk areas.
- The system shall consider historical fraud reports at the same location.

---

### 5.7 Composite Scam Risk Scoring

- The system shall generate a unified Scam Risk Score between 0 and 100.
- The scoring model shall combine:
  - Registry validation
  - Domain authenticity
  - Offer letter analysis
  - Salary deviation
  - Location risk
  - User reports
- The system shall provide a breakdown of contributing risk factors.
- The system shall categorize results:
  - 0–30: Low Risk
  - 31–60: Medium Risk
  - 61–100: High Risk

---

### 5.8 Verified Employer Trust Badge

- The system shall issue trust badges to verified employers.
- Verification shall require multi-factor validation.
- Trust badges shall have validity periods.
- The system shall support badge revocation upon fraud detection.

---

### 5.9 User Reporting System

- Users shall be able to report suspected scams.
- The system shall allow evidence uploads.
- Anonymous reporting shall be supported.
- Report data shall improve detection models.

---

## 6. Non-Functional Requirements

### 6.1 Performance

- Verification responses shall be delivered within 5 seconds for most requests.
- The system shall support concurrent users without degradation.

### 6.2 Scalability

- The system shall support horizontal scaling.
- Architecture shall handle growing verification volumes.

### 6.3 Security

- All communications shall use encrypted transport (TLS).
- User data shall be encrypted at rest.
- Access control shall enforce role-based permissions.

### 6.4 Privacy

- The system shall collect minimal required user data.
- User consent shall be required for processing.
- Users shall have rights to access and delete data.

### 6.5 Reliability

- The system shall maintain high availability.
- Data backups shall be performed regularly.

---

## 7. Risk & Ethical Considerations

- The system may generate false positives; an appeal process shall be available.
- New startups shall not be unfairly penalized.
- The system shall provide guidance, not legal guarantees.
- Fraud scoring methodology shall be transparent at a high level.
- Data usage shall comply with Indian data protection regulations.

---

## 8. Success Metrics

- Monthly active users
- Number of job verifications processed
- Reduction in reported fraud exposure
- False positive rate below acceptable threshold
- Number of verified employers onboarded

---

## 9. Future Scope

- Integration with job portals
- Browser extension for real-time verification
- Advanced fraud intelligence network
- Government collaboration for employment safety monitoring
- Predictive modeling for emerging scam patterns

---

**End of Document**
