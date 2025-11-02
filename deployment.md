
# Deployment

Suggested deployment architecture:
1. Containerize model + preprocessing (Docker).
2. Provide a secure API endpoint (FHIR-aware) for scoring.
3. Start with nightly batch scoring or an on-demand scoring hook at discharge.
4. Integrate with EHR UI to show risk score + top contributing factors.
5. Implement monitoring for data drift and model performance.

**Security & Compliance**
- Sign BAAs with vendors, encrypt PHI in transit and at rest, maintain audit logs.
