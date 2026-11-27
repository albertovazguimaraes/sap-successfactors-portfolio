# Exercise 01 — MDF Data Modeling & Extensibility

## Project: Solvane Tech Solutions

### 1. Business Context

Solvane Tech Solutions is a fictional multinational technology company expanding its operations into Portugal.

As part of its HR digital transformation initiative, the company needs a way to record and manage cloud certifications held by its technical employees.

### 2. Business Requirement

The HR team needs a custom field in SAP SuccessFactors Employee Central to store each employee's cloud certification level.

The solution must:

- Support different certification types.
- Use a standardized list of certification values.
- Allow HR administrators to create and manage certification records.
- Be extensible for future certification types.

### 3. Functional Solution

The solution was implemented using SAP SuccessFactors Metadata Framework (MDF).

**Step 1 — Picklist Creation**

Created a custom picklist named `Solvane Cloud Certifications`, with the following values:

- AWS Solutions Architect
- SAP SuccessFactors Consultant
- Azure Cloud Engineer

**Step 2 — Custom MDF Object Creation**

Created the custom MDF object `cust_SolvaneTechCertification` with the following configuration:

- Label: Solvane Tech Cloud Certification
- Effective Dating: Basic
- API Visibility: Editable
- Status: Active

Added a field named `Certification Type`, linked to the custom picklist.

Added a field named `Employee`.

Added a field named `Valid To`.

**Step 3 — Record Creation**

Created a test record in Manage Data:

- Record ID: `CERT_LIS_001`
- Certification Type: AWS Solutions Architect
- Effective Start Date: 01 January 2026
- Valid To: 31 December 2026
- Employee: Alberto Guimarães

### 4. Validation

The configuration was validated in SAP SuccessFactors by confirming that:

- The custom MDF object was available in Manage Data.
- The certification record could be created and saved.
- The Certification Type field displayed the configured picklist values.
- The record was accessible for consultation and editing.

### 5. Technologies & Functional Areas

- SAP SuccessFactors Employee Central
- Metadata Framework (MDF)
- Configure Object Definitions
- Pick List Center
- Manage Data

### 6. Demonstration

A practical video walkthrough demonstrating the MDF configuration and validation process in SAP SuccessFactors Employee Central.

▶️ [Watch the video demonstration on YouTube](https://youtu.be/jguMSidy9BM)

**Video visibility:** Unlisted

### 7. Project Scope

This is a fictional hands-on implementation exercise developed in a SAP SuccessFactors practice environment. All company and employee-related data used in the exercise are fictitious.

---

## 8. Visual Evidence

The following screenshots document the configuration and validation steps performed in SAP SuccessFactors.

### 8.1 Picklist Configuration

Creation of the custom picklist `Solvane Cloud Certifications`, including the certification values.

<img src="evidence/01-picklist-center.png.png" width="800" />

### 8.2 Custom MDF Object Definition

Configuration of the custom MDF object `cust_SolvaneTechCertification`.

<img src="evidence/02-mdf-object-definition.png.png" width="800" />

### 8.3 MDF Object Fields

Definition of the custom fields used to manage employee cloud certifications.

<img src="evidence/03-mdf-object-fields.png.png" width="800" />

### 8.4 Final Validation — Manage Data

Creation and validation of a certification record using the custom MDF object.

<img src="evidence/04-mdf-validation.png.png" width="800" />
