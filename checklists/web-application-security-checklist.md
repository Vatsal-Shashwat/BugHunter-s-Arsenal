# Web Application Security Checklist

A practical checklist for reviewing web application security during authorized assessments.

Use this checklist to track what has been reviewed, what needs further investigation, and what remains incomplete.

> **Note:** Only test applications you own or have explicit permission to assess. Follow the defined scope and testing rules.

---

## 1. Application Mapping

- [ ] Identify the application's main functionality.
- [ ] List publicly accessible pages and endpoints.
- [ ] Identify user roles and their permissions.
- [ ] Map important user workflows.
- [ ] Identify forms, input fields, and file upload features.
- [ ] Identify API endpoints used by the frontend.
- [ ] Note important application dependencies and integrations.

## 2. Authentication

- [ ] Review registration and login functionality.
- [ ] Review password reset and account recovery flows.
- [ ] Check whether authentication errors reveal unnecessary information.
- [ ] Review multi-factor authentication availability.
- [ ] Check account verification workflows.
- [ ] Review login rate-limiting and abuse protections.

## 3. Session Management

- [ ] Review session cookie security attributes.
- [ ] Check session expiration behavior.
- [ ] Review logout and session invalidation.
- [ ] Check whether sensitive actions require appropriate re-authentication.
- [ ] Review session behavior after password changes.
- [ ] Check for unnecessary exposure of session information.

## 4. Access Control

- [ ] Identify authorization requirements for sensitive actions.
- [ ] Review access restrictions across different user roles.
- [ ] Check whether users can access only their permitted resources.
- [ ] Review authorization on server-side API endpoints.
- [ ] Check access to administrative functionality.
- [ ] Review object-level access control.

**Reference:** [IDOR](../docs/vulnerabilities/idor.md)

## 5. Input Validation

- [ ] Identify all user-controlled input points.
- [ ] Review server-side validation.
- [ ] Check handling of unexpected input formats.
- [ ] Review output encoding.
- [ ] Check whether input is safely handled in database operations.
- [ ] Review error handling for invalid input.

**References:**
- [SQL Injection](../docs/vulnerabilities/sqli.md)
- [Cross-Site Scripting](../docs/vulnerabilities/xss.md)
- [Server-Side Request Forgery](../docs/vulnerabilities/ssrf.md)
- [Server-Side Template Injection](../docs/vulnerabilities/ssti.md)
- [Command Injection](../docs/vulnerabilities/command_injection.md)

## 6. File Uploads

- [ ] Review allowed file types.
- [ ] Review file size restrictions.
- [ ] Check server-side file validation.
- [ ] Review uploaded file storage and access permissions.
- [ ] Check whether uploaded files can be executed by the server.
- [ ] Review filename handling and storage paths.
- [ ] Check whether uploaded content is safely served to users.

**Reference:** [File Upload Security](../docs/vulnerabilities/File_Upload.md)

## 7. Cross-Site Request and Resource Handling

- [ ] Review CSRF protections on sensitive actions.
- [ ] Check whether state-changing operations use appropriate HTTP methods.
- [ ] Review external URL handling.
- [ ] Check redirect validation.
- [ ] Review resource access and server-side file handling.

**References:**
- [CSRF](../docs/vulnerabilities/csrf.md)
- [SSRF](../docs/vulnerabilities/ssrf.md)
- [LFI/RFI](../docs/vulnerabilities/lfi_rfi.md)

## 8. Business Logic

- [ ] Map important business workflows.
- [ ] Review restrictions on sensitive operations.
- [ ] Check whether workflow steps are enforced server-side.
- [ ] Review transaction and payment state handling.
- [ ] Check whether repeated requests are handled safely.
- [ ] Review user-controlled values used in important decisions.

## 9. Security Configuration

- [ ] Review HTTPS enforcement.
- [ ] Review Content Security Policy.
- [ ] Check security-related HTTP response headers.
- [ ] Review CORS configuration.
- [ ] Check cookie security attributes.
- [ ] Review unnecessary exposed services and application information.
- [ ] Check whether debug functionality is disabled in production.

## 10. Error Handling and Information Exposure

- [ ] Review application error messages.
- [ ] Check whether stack traces are exposed.
- [ ] Review publicly accessible configuration or backup files.
- [ ] Check whether sensitive information appears in responses.
- [ ] Review application logging for sensitive data exposure.

## 11. Evidence and Reporting

- [ ] Record the affected endpoint or functionality.
- [ ] Document the expected and observed behavior.
- [ ] Record the date and time of the observation.
- [ ] Capture appropriate evidence without collecting unnecessary sensitive data.
- [ ] Document impact and reproduction conditions.
- [ ] Assign a severity based on verified impact.
- [ ] Include remediation recommendations.
- [ ] Re-test fixes only within the authorized scope.

---

## Assessment Summary

| Area | Status | Notes |
| --- | --- | --- |
| Application Mapping | Not Started | |
| Authentication | Not Started | |
| Session Management | Not Started | |
| Access Control | Not Started | |
| Input Validation | Not Started | |
| File Uploads | Not Started | |
| Business Logic | Not Started | |
| Security Configuration | Not Started | |
| Error Handling | Not Started | |
| Evidence and Reporting | Not Started | |

**Status options:** Not Started · In Progress · Reviewed · Needs Further Review

---

*This checklist supports structured security reviews. A checked item does not automatically mean a vulnerability exists, and an unchecked item does not prove the application is vulnerable.*
