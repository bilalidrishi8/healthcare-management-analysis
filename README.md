# 🏥 Healthcare Data Analysis — SQL (PostgreSQL)

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=for-the-badge&logo=postgresql&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-Analysis-4169E1?style=for-the-badge&logo=databricks&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Measures-512BD4?style=for-the-badge)
![GitHub](https://img.shields.io/badge/GitHub-Portfolio-181717?style=for-the-badge&logo=github)

---

## 📌 Project Overview

This is an end-to-end **Healthcare Data Analytics Project** built to analyze healthcare operations, patient activity, medical services, doctors, departments, appointments, diagnoses, medications, procedures, billing, and insurance information.

The project uses **PostgreSQL and SQL** for data management and analysis and **Power BI** for interactive business intelligence and dashboard reporting.

The goal is to transform raw healthcare data into clear, actionable insights that can support operational and financial decision-making.

---

## 🎯 Project Objectives

- Analyze patient demographics and healthcare activity.
- Analyze doctor and department performance.
- Understand appointment and encounter trends.
- Identify common diagnoses.
- Analyze medication usage.
- Analyze medical procedures and costs.
- Evaluate billing and insurance payments.
- Identify outstanding balances.
- Develop healthcare KPIs.
- Build an interactive Power BI dashboard.

---

## 🗂️ Dataset

The project contains 10 interconnected datasets:

| Dataset | Description |
|---|---|
| `patients.csv` | Patient information |
| `doctors.csv` | Doctor information and specialties |
| `departments.csv` | Hospital department information |
| `appointments.csv` | Patient appointment records |
| `encounters.csv` | Healthcare encounter records |
| `diagnoses.csv` | Patient diagnosis information |
| `procedures.csv` | Medical procedure records and costs |
| `medications.csv` | Medication and prescription records |
| `billing.csv` | Healthcare billing and payment records |
| `insurance_providers.csv` | Insurance provider information |

---

## 🗄️ Database Schema

```text
                    ┌──────────────────────┐
                    │ Insurance Providers  │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │       Patients       │
                    └───────┬───────┬──────┘
                            │       │
             ┌──────────────┘       └───────────────┐
             ▼                                       ▼
     ┌────────────────┐                    ┌────────────────┐
     │  Appointments  │                    │   Encounters   │
     └───────┬────────┘                    └───────┬────────┘
             │                                     │
             │                         ┌───────────┼───────────┐
             │                         ▼           ▼           ▼
             │                    Diagnoses    Procedures   Billing
             │
             ▼
        ┌───────────┐
        │  Doctors  │
        └─────┬─────┘
              │
              ▼
        ┌────────────┐
        │Departments │
        └────────────┘

        Patients
            │
            ▼
       Medications
