
# Data Strategy

**Potential data sources**
- Electronic Health Records (EHR): diagnoses, labs, vitals, medications
- Demographics: age, sex, ZIP-level social risk proxies
- Utilization history: prior admissions, ED visits
- Discharge & care plan fields: follow-up scheduled, home health referrals
- Optional: remote monitoring device data, social determinants

**Label definition**
- Label = 1 if patient is readmitted as an inpatient within 30 days of discharge; else 0.

**Privacy & access**
- Use de-identified data for model development where possible.
- Implement role-based access controls and audit logging.
