# Rozgaar Suraksha AI

Rozgaar Suraksha AI is an employment verification and scam detection system designed to protect job seekers in India from fraudulent job offers, fake walk-in interviews, unrealistic salary traps, and recruiter impersonation.

The platform evaluates job-related inputs using structured validation mechanisms and AI-based risk assessment models to generate a Scam Risk Score before a candidate engages with an employer.

---

## Problem

Employment fraud is increasing across digital platforms in India. Common scam patterns include:

- Fake companies issuing fabricated offer letters
- Email and domain spoofing by impersonated recruiters
- High-salary bait advertisements with no experience requirements
- Fraudulent walk-in interviews in unsafe locations
- Upfront payment demands for job confirmation

Women, students, and candidates from Tier-2/Tier-3 regions are particularly vulnerable to such schemes. There is currently no unified verification layer that helps candidates assess job authenticity before taking action.

---

## Solution Overview

Rozgaar Suraksha AI provides a multi-layer verification framework that analyzes:

- Company registration authenticity
- Offer letter document integrity
- Email and domain legitimacy
- Salary reasonableness
- Interview location risk
- Historical fraud reports

The system aggregates risk indicators and produces a Scam Risk Score (0–100) along with actionable safety recommendations.

---

## Core Features

- Company registry verification
- Offer letter OCR and forgery detection
- Email/domain spoof detection
- Salary anomaly detection
- Walk-in interview scam identification
- Interview location risk analysis
- Composite scam risk scoring
- Verified Employer Trust Badge system
- User fraud reporting mechanism

---

## System Architecture

The system follows a modular service-based architecture:

- Client Layer (Web, Mobile, Browser Extension)
- API Gateway
- Verification Services
- AI/ML Processing Modules
- Risk Scoring Engine
- Secure Data Storage Layer
- External Registry & Domain Integrations

Detailed technical design is available in `design.md`.

---

## Target Users

- Students and fresh graduates
- Women job seekers
- Rural and Tier-2/Tier-3 candidates
- Universities and placement cells
- Government employment monitoring bodies
- Verified employers

---

## Impact

Rozgaar Suraksha AI strengthens India’s employment safety ecosystem by:

- Reducing exposure to fraudulent job schemes
- Protecting vulnerable job seekers
- Increasing transparency in recruitment processes
- Encouraging responsible employer verification

---

## Scam Risk Score Categories

- 0–30 → Low Risk
- 31–60 → Medium Risk
- 61–100 → High Risk

The score is derived from weighted validation signals across multiple verification layers.

---

## Repository Structure

