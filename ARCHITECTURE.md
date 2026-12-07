# System Architecture — SIH26047 (CliniCasePro)

## 1. High-Level Data Flow
```text
[Clinician Browser / Tablet]
        │
        ├──► 4-Stage Case Capture (Demographics, LSMC, AYUSH Pariksha, Vitals)
        │
        ├──► LocalStorage Offline Cache (Zero-downtime clinic resilience)
        │
        ├──► Firebase Auth & Cloud Firestore (Longitudinal Patient Registry: V1, V2...)
        │
        ├──► Gemini AI Clinical Synthesis Engine (Rubric, NAMASTE & ICD-11 Mapping)
        │
        └──► HL7 FHIR R4 Bundle Generator (ABDM Indian Patient Summary Export)
