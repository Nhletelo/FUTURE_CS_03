---

# 🔐 API Security Risk Analysis

**Cyber Security Task 3 – Future Interns (2026)**

---

## 📌 Overview

This project presents a **read-only API Security Risk Analysis** conducted on a public test API.

The goal of this assessment was to identify common API security weaknesses, evaluate potential risks, and provide practical remediation recommendations — similar to how real-world security consultants assess SaaS platforms.

---

## 🎯 Objectives

* Analyze a public API safely and ethically
* Identify common API vulnerabilities
* Assess authentication and access control
* Explain risks in simple business terms
* Recommend security improvements

---

## 🌐 API Tested

* **JSONPlaceholder (Test API)**
* [https://jsonplaceholder.typicode.com](https://jsonplaceholder.typicode.com)

This API is publicly available and designed for testing and learning purposes.

---

## 🛠 Tools Used

* Postman – API request testing
* Browser Developer Tools – Inspecting headers and responses

---

## 🧪 Methodology

The following approach was used during testing:

1. Reviewed API documentation
2. Sent requests using Postman
3. Inspected:

   * Authentication requirements
   * Headers
   * Response data
4. Identified security risks
5. Classified risk severity
6. Provided remediation recommendations

⚠️ **Note:**
All testing was **read-only** and performed within ethical guidelines. No exploitation or harmful actions were conducted.

---

## ⚠️ Key Findings

### 🔴 High Risks

* No authentication required
* Broken authorization (access to other users' data)

### 🟠 Medium Risks

* Excessive data exposure
* No rate limiting

### 🟡 Low Risk

* Weak input validation

---

## Risk Summary

| Risk                    | Severity | Impact                  |
| ----------------------- | -------- | ----------------------- |
| No Authentication       | High     | Unauthorized access     |
| Broken Authorization    | High     | Data privacy violation  |
| Excessive Data Exposure | Medium   | Sensitive data exposure |
| No Rate Limiting        | Medium   | API abuse / DoS risk    |
| Weak Input Validation   | Low      | Data integrity issues   |

---

##  Business Impact

If these vulnerabilities existed in a real SaaS application, they could lead to:

* Data breaches
* Unauthorized data access
* System abuse and downtime
* Reputational damage
* Legal and compliance risks (e.g., POPIA, GDPR)

---

## 🛡️ Recommendations

To improve API security:

* Implement **authentication** (JWT, OAuth 2.0)
* Enforce **role-based access control (RBAC)**
* Apply **rate limiting and throttling**
* Limit data returned in API responses
* Validate and sanitize all inputs
* Monitor API activity with logging tools

---

## Screenshots

Screenshots included in this repository demonstrate:

* API requests and responses
* Lack of authentication
* Data exposure in responses
* Authorization issues
* Input validation testing

---

## References

* OWASP API Security Top 10
* API Security Checklist
* JSONPlaceholder Documentation

---

## 👨‍💻 Author

**[Nhletelo Shibambu]**
Cyber Security Enthusiast

---

## 🚀 Acknowledgement

This project was completed as part of the **Future Interns Cyber Security Program (2026)**.

---
