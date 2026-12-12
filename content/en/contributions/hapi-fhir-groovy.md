---
title: "HAPI FHIR Groovy"
date: 2026-10-12
weight: 10
draft: false
description: "Extended HAPI FHIR R4 server with hot-reloadable Groovy scripting, Keycloak security, dynamic IG management, and Prometheus/Grafana observability."
featured_image: "/images/groovy_scripting.png"
tags: ["FHIR", "HAPI FHIR", "Groovy", "Java", "Keycloak", "Prometheus", "Grafana", "Healthcare"]
---

**HAPI FHIR Groovy** is a development and reference distribution of the HAPI FHIR R4 server extended for regulated production clinical environments. It adds runtime extensibility, security, and operational observability on top of HAPI FHIR without requiring full server redeploys for business rule updates.

### Key Capabilities

- **Dynamic Groovy Scripting:** Hot-reloadable Interceptors and Resource Providers for business rules and validation logic.
- **Security & Auditing:** OAuth2/JWKS integration with Keycloak and automated FHIR `AuditEvent` logging for compliance.
- **Dynamic IG & Terminology Management:** Runtime loading of FHIR Implementation Guides and terminology capabilities.
- **Observability & Operations:** Structured JSON logging, Prometheus metrics, Grafana dashboards, background job management, and Karate API tests.

### Links

- [View source on GitHub](https://github.com/gjergjsheldija/hapi-fhir-groovy)

### Related Blog Posts

- [Dynamic FHIR Logic: Hot-Reloading Business Rules with Groovy](/blog/2026-03-16-fhir-dynamic-scripting-groovy/)
- [Securing FHIR APIs with OAuth2 and JWKS](/blog/2026-03-16-fhir-security-oauth2-jwks/)
- [Dynamic IG Management in HAPI FHIR](/blog/2026-03-16-fhir-dynamic-ig-management/)
- [Observability for FHIR Servers with Prometheus and Grafana](/blog/2026-03-16-fhir-observability-prometheus-grafana/)
- [Automated AuditEvent Compliance in HAPI FHIR](/blog/2026-03-16-fhir-auditevent-compliance/)
