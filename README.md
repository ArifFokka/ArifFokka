# Hi, I'm Arif 👋

**SAP ABAP & Integration Developer · Oracle APEX / PL-SQL Developer · Python (FastAPI)**

I build the glue between ERP systems and the rest of the business: SAP S/4HANA OData services,
Python middleware APIs, Oracle PL/SQL back ends, and migrations of legacy Oracle Forms to modern web stacks.
7+ years in pharmaceutical, healthcare and hospitality software.

📍 Dhaka, Bangladesh · 🌐 Open to remote freelance / contract work (EU, US, Middle East time zones)

---

### 🔧 What I do

- **SAP S/4HANA integration**: custom OData services (SEGW, deep insert, CSRF flow), SICF REST handlers, ABAP reports (ALV, BAPI, SmartForms), batch jobs
- **Integration middleware**: Python **FastAPI** services that connect external systems to SAP and Oracle, with JWT auth, schedulers, retry/status tracking and SMS/OTP notifications
- **Oracle APEX applications**: full business apps (ERP modules, regulatory systems, hospital management) with interactive reports/grids, dynamic actions, REST/JSON, AJAX and BI Publisher reports
- **Oracle Forms → Web migration**: converting `.fmb` forms into PostgreSQL/PL-SQL functions that return JSON for a web front end, using a repeatable playbook (read, create, update, delete, LOVs, master-detail)
- **Database engineering**: Oracle 19c, PL/SQL packages, PostgreSQL, query tuning, data migration and reconciliation
- **Reporting & BI**: Tableau, Power BI, Oracle BI Publisher

### 🧰 Tech stack

![SAP](https://img.shields.io/badge/SAP_S%2F4HANA-0FAAFF?style=flat&logo=sap&logoColor=white)
![ABAP](https://img.shields.io/badge/ABAP-0FAAFF?style=flat&logo=sap&logoColor=white)
![OData](https://img.shields.io/badge/OData_%2F_SEGW-555?style=flat)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=flat&logo=django&logoColor=white)
![Oracle](https://img.shields.io/badge/Oracle_19c-F80000?style=flat&logo=oracle&logoColor=white)
![PL/SQL](https://img.shields.io/badge/PL%2FSQL-F80000?style=flat&logo=oracle&logoColor=white)
![Oracle APEX](https://img.shields.io/badge/Oracle_APEX-F80000?style=flat&logo=oracle&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Tableau](https://img.shields.io/badge/Tableau-E97627?style=flat&logo=tableau&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat&logo=powerbi&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)

### 🏗️ Selected work (client code is private — summaries only)

| Project | What it does | Stack |
|---|---|---|
| **SAP order-integration platform behind [SHC100](https://shc100.squaregroup.com/)**: Square Pharma's nationwide ordering app for chemist shops (launched Nov 2026) | I built the ERP-side integration API that the app (and Square Hospital) use to place orders: JWT login, customer registration, order intake saved instantly in Oracle, background posting to SAP S/4HANA as sales orders via OData deep insert, then bulk pull-back of invoices and collection status with acknowledgement so no order is lost. A separate order-confirmation API hands SAP sales-order details to the DIDS notification system. Scheduled retry jobs, health checks and SMS/OTP included | FastAPI, Oracle 19c, SAP OData (SEGW), ABAP, JWT, APScheduler |
| **Hotel PMS modernisation** | Migrating ~30 Oracle Forms screens (reservations, rates calendar, folios, room status, guest history) to PostgreSQL functions returning JSON for a new web UI | Oracle Forms, PostgreSQL, PL/pgSQL, JSONB |
| **Pharma ERP & regulatory systems** | ERP modules and DGDA regulatory annexure system; sales data analysis (IMS, MSP, 4P) | Oracle APEX, PL/SQL, BI Publisher, JavaScript |
| **Hospital management system** | Patient, billing and clinical modules for an eye hospital, built as an Oracle APEX application | Oracle APEX, PL/SQL, JSON |

### 📰 In the news

SHC100 launch (26 Nov 2026) was covered by *Dhaka Tribune* (front page), *The Financial Express* and *New Age*:
"Square Pharma launches digital product ordering platform for chemist shops."

### 🎓 Education

- M.Sc. Applied Statistics & Data Science, Jahangirnagar University
- B.Sc. Computer Science & Engineering, Bangladesh University

### 📫 Contact

- Email: mdarifhossain089@gmail.com
- LinkedIn: [linkedin.com/in/ariffokka](https://www.linkedin.com/in/ariffokka/)
- Upwork: <!-- add your Upwork profile URL -->
