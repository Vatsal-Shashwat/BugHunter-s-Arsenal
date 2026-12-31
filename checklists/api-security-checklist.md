# API Security Checklist

A practical checklist for reviewing API security during authorized assessments.

The goal is to understand how an API handles authentication, authorization, data, requests, and errors.

> **Important:** Only assess APIs you own or have explicit permission to test. Follow the defined scope and testing rules.

---

## 1. API Discovery and Mapping

- [ ] Identify available API base URLs.
- [ ] Identify API versions.
- [ ] Document discovered endpoints.
- [ ] Record supported HTTP methods.
- [ ] Identify public and authenticated endpoints.
- [ ] Review API documentation, if available.
- [ ] Identify endpoints used by different application roles.
- [ ] Document important request and response formats.

## 2. Authentication

- [ ] Identify the authentication mechanism.
- [ ] Review token expiration behavior.
- [ ] Check how invalid or expired credentials are handled.
- [ ] Review token storage and transmission.
- [ ] Check whether sensitive endpoints require authentication.
- [ ] Review account recovery and token renewal workflows.
- [ ] Check whether authentication errors expose unnecessary details.

## 3. Authorization

- [ ] Review authorization requirements for each endpoint.
- [ ] Check whether permissions are enforced server-side.
- [ ] Review role-based access restrictions.
- [ ] Check object-level access control.
- [ ] Review administrative API permissions.
- [ ] Check access restrictions for sensitive operations.
- [ ] Verify that users cannot access resources outside their permissions.

**Reference:** [IDOR](../docs/vulnerabilities/idor.md)

## 4. Input and Request Validation

- [ ] Review required and optional parameters.
- [ ] Check server-side validation of request data.
- [ ] Review handling of unexpected data types.
- [ ] Check request size restrictions.
- [ ] Review parameter validation.
- [ ] Check handling of malformed requests.
- [ ] Review file and content-type validation where applicable.

**References:**
- [SQL Injection](../docs/vulnerabilities/sqli.md)
- [Cross-Site Scripting](../docs/vulnerabilities/xss.md)
- [Server-Side Request Forgery](../docs/vulnerabilities/ssrf.md)

## 5. Data Exposure

- [ ] Review API responses for unnecessary fields.
- [ ] Check whether sensitive information is returned.
- [ ] Review data visibility across user roles.
- [ ] Check whether internal application details are exposed.
- [ ] Review error responses for sensitive information.
- [ ] Check whether API responses contain unnecessary metadata.
- [ ] Review sensitive information handling in logs.

## 6. Rate Limiting and Resource Management

- [ ] Review rate limits on authentication endpoints.
- [ ] Check whether sensitive operations have appropriate request limits.
- [ ] Review pagination limits.
- [ ] Check maximum request and upload sizes.
- [ ] Review resource-intensive API operations.
- [ ] Check whether abuse protections are consistently applied.
- [ ] Document endpoints where limits appear absent or inconsistent.

## 7. HTTP Methods and Headers

- [ ] Review supported HTTP methods.
- [ ] Check whether unsupported methods are handled appropriately.
- [ ] Review security-related response headers.
- [ ] Check CORS configuration where applicable.
- [ ] Review content-type handling.
- [ ] Check HTTPS enforcement.
- [ ] Review caching behavior for sensitive responses.

## 8. API Configuration

- [ ] Review API documentation exposure.
- [ ] Check whether debug endpoints are publicly accessible.
- [ ] Review deprecated API versions.
- [ ] Check access restrictions on internal endpoints.
- [ ] Review environment-specific configuration.
- [ ] Check whether unnecessary endpoints are exposed.
- [ ] Review third-party API integrations.

## 9. Error Handling

- [ ] Review API error response consistency.
- [ ] Check whether stack traces are exposed.
- [ ] Review status code usage.
- [ ] Check whether errors reveal internal paths or implementation details.
- [ ] Review handling of invalid authentication.
- [ ] Check handling of unexpected server-side errors.

## 10. Evidence and Reporting

- [ ] Record the affected API endpoint.
- [ ] Document the HTTP method.
- [ ] Record relevant request and response details.
- [ ] Remove or redact sensitive tokens and personal data.
- [ ] Document expected versus observed behavior.
- [ ] Record the assessment date.
- [ ] Explain verified security impact.
- [ ] Include practical remediation recommendations.
- [ ] Re-test fixes within the authorized scope.

---

## Assessment Summary

| Area | Status | Notes |
| --- | --- | --- |
| API Discovery | Not Started | |
| Authentication | Not Started | |
| Authorization | Not Started | |
| Input Validation | Not Started | |
| Data Exposure | Not Started | |
| Rate Limiting | Not Started | |
| HTTP Methods and Headers | Not Started | |
| API Configuration | Not Started | |
| Error Handling | Not Started | |
| Evidence and Reporting | Not Started | |

**Status options:** Not Started · In Progress · Reviewed · Needs Further Review

---

*This checklist is a review aid, not proof of a vulnerability. Findings should be validated and documented responsibly.*
