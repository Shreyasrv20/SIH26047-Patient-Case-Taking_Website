# SIH26047: Intelligent Patient Case-Taking Software (`CliniCasePro`)

**Live Demo:** [https://shreyasrv20.github.io/SIH26047-Patient-Case-Taking_Website/](https://shreyasrv20.github.io/SIH26047-Patient-Case-Taking_Website/)

## Overview
Built for **Smart India Hackathon (PS ID: SIH26047)**, `CliniCasePro` is a holistic clinical and AYUSH patient case-taking web application designed to streamline consultations, standardize symptom recording, and ensure ABDM interoperability.

## Key Features
* **4-Stage Clinical Workflow:** Guided capture of Demographics & Chief Complaints (with VAS severity), LSMC Symptomatology & Modalities, Constitutional Generals & AYUSH Assessment (*Deha Prakriti*, *Agni*, *Koshtha*, *Nadi/Jihva*), and Mental Sphere & Vitals.
* **ABDM & DPDP 2023 Compliance:** Integrated ABHA Health ID format validation (`XX-XXXX-XXXX-XXXX`), informed patient consent gating, and one-click **HL7 FHIR R4 / ABDM Indian Patient Summary (INPS)** JSON bundle export.
* **Cloud & Offline Resilience:** Real-time Cloud Firestore longitudinal patient registry with multi-visit tracking (`V1`, `V2`...) and automatic browser LocalStorage fallback for offline clinic environments.
* **Clinical Totality & Rubric Synthesis:** Automated vital sign flagging, standardized repertory/NAMASTE/ICD-11 rubric mapping, and printable EMR case sheets.

## Tech Stack
* **Frontend:** HTML5, Tailwind CSS, Vanilla JavaScript (ES Modules)
* **Backend & Database:** Firebase Authentication, Cloud Firestore, LocalStorage Offline Fallback
* **Standards:** HL7 FHIR R4, ABDM INPS, ICD-11 / NAMASTE Terminology


* **Shreyas R V** ([@Shreyasrv20](https://github.com/Shreyasrv20))
