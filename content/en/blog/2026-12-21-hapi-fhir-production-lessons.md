---
title: "What 10 FHIR Posts Taught Me About Running HAPI in Production"
date: 2026-12-21T08:00:00Z
draft: false
featured_image: "/images/hapi-fhir-production-lessons.svg"
categories: ["Engineering", "Healthcare"]
tags: ["FHIR", "HAPI FHIR", "Architecture", "Operations", "Observability", "Security", "Engineering Leadership"]
author: "Gjergj Sheldija"
description: "Ten posts, one server. Looking back at the HAPI FHIR series, the tutorials were the easy part. Here is what actually mattered once real clinical traffic hit the system, and what I would do first if I started again."
---
# What 10 FHIR Posts Taught Me About Running HAPI in Production

Back in March I published a batch of posts on HAPI FHIR in one go: security, auditing, logging, observability, background jobs, terminology, dynamic IGs, Groovy scripting, testing with Karate, and before that, sandboxes with Synthea and Flexporter. Each one was a tutorial. Step 1, Step 2, Step 3, an Architect's Verdict at the end.

Tutorials are honest about *how*. They are less honest about *which one first* and *what it costs you later*. Nine months on, with the server carrying real traffic, I want to go back over the series and say the things a tutorial doesn't.

This is not a summary. If you want the configuration, the links are there. This is the ordering, the trade-offs, and the parts I got wrong.

## 1. Observability Is Not Chapter Five. It Is Chapter Zero.

In the series, [Prometheus and Grafana]({{< relref "2026-03-16-fhir-observability-prometheus-grafana.md" >}}) sat in the middle, like a nice-to-have once the "real" features were done. That ordering was wrong, and I'd flip it today.

Every other lesson in this post was learned by looking at a graph. Slow searches, runaway reindex jobs, token validation latency, terminology cache misses: none of them announce themselves. A FHIR server degrades quietly. It keeps returning `200 OK`, just slower, and the first person to notice is a clinician waiting on a form.

If you are standing up HAPI today: metrics on the interceptor pointcuts, request latency by resource type and by search parameter, and an alert on p95 before you write your first custom interceptor. You can't tune what you never measured.

## 2. Correlation IDs Are the Cheapest Thing You Will Ever Regret Skipping

[Structured JSON logging]({{< relref "2026-03-16-fhir-structured-json-logging.md" >}}) sounds like hygiene. It is. But the part of that post that earned its keep was a single section near the end: correlation IDs.

A FHIR transaction Bundle fans out. One request becomes dozens of resource operations, a terminology lookup, an audit write, maybe a subscription trigger. Without a request ID carried through every one of those, you are grepping timestamps and guessing. With it, a support ticket becomes a single query.

Put the correlation ID in the log, in the AuditEvent, and in the response header. Same value, three places. That's the whole lesson.

## 3. Audit Is a Product Feature, Not a Log File

The [AuditEvent post]({{< relref "2026-03-16-fhir-auditevent-compliance.md" >}}) argued for FHIR-native audit trails over plain logs. I still believe that, and in a regulated environment I believe it more.

What I underestimated was volume. Audit every read on a busy server and the AuditEvent table grows faster than the clinical data it describes. Here's the trade-off nobody puts in the tutorial: the auditor wants everything, your database wants less, and your search indexes want nothing at all.

What works: audit to a separate sink, not the same partition as clinical resources. Decide retention with your quality and privacy people before go-live, not after the disk alert. And treat the audit trail as something someone will *query*, because they will, usually during an incident and usually in a hurry.

## 4. Authentication Is a Weekend. Authorization Is the Project.

The [OAuth2 and JWKS post]({{< relref "2026-03-16-fhir-security-oauth2-jwks.md" >}}) ended with "From Authn to Authz", and that title turned out to be the most accurate sentence in it.

Validating a Bearer token against a JWKS endpoint is a solved problem. Cache the keys, handle rotation, reject expired tokens, done. Deciding what *this* user may see of *this* patient, across compartments, with SMART scopes that were designed for apps and not for your org chart, is where the months go.

If you are planning the work, plan it the other way round from how the docs present it. Authentication is the small line item. Authorization rules, their tests, and the arguments with product about what "care team" means, are the large one.

## 5. Background Jobs Will Find You on a Friday

Bulk Export, `$reindex`, `$expunge`. In the [background jobs post]({{< relref "2026-03-16-fhir-background-jobs-management.md" >}}) I showed how to monitor and cancel them. In production, the lesson is simpler: these jobs compete with live traffic for the same database, and HAPI will not protect you from yourself.

A reindex started at the wrong moment looks exactly like an outage from the clinician's side. So: schedule heavy jobs, cap their concurrency, and make "is a batch job running right now" the first panel on the dashboard from lesson 1. Everything in this list connects back to that one.

## 6. Every IG Install Is a Database Migration in Disguise

[Dynamic IG management]({{< relref "2026-03-16-fhir-dynamic-ig-management.md" >}}) without restarts is genuinely useful. It also hides a sharp edge I flagged in the post and want to repeat louder: a new SearchParameter means reindexing, and reindexing means lesson 5.

Loading an IG at runtime feels like a config change. Operationally it is a schema change, and it deserves the same ceremony: a change record, a staging run against production-sized data, and a plan for the reindex window. Under design control this isn't optional anyway, but even outside MedTech it will save you a bad afternoon.

## 7. Hot-Reloading Business Rules Is a Superpower and a Liability

The [Groovy scripting post]({{< relref "2026-03-16-fhir-dynamic-scripting-groovy.md" >}}) is the one I get the most questions about, and the one I'd add the biggest warning label to.

Hot-reloadable interceptors let you fix a mapping or add a validation rule without a release. That's the superpower. The liability is that you now have production logic that bypassed your release process. In a regulated org that is a conversation with your quality team you want to have *before* the first script goes live, not after.

My rule now: scripts are versioned, tested with Spock like any other code, deployed through the same pipeline, and their load is itself an audited event. Dynamic does not mean undocumented.

## 8. Terminology Is Where Your Latency Actually Lives

[Terminology services]({{< relref "2026-03-16-fhir-terminology-capabilities.md" >}}) look like a reference-data problem. In practice they are a performance problem. Validation calls `$validate-code`, forms call `$expand`, and a large ValueSet expansion on every request will quietly become your slowest endpoint.

Cache expansions, pin versions, and know which code systems you host locally versus resolve remotely. The post ended on versioning and caching. In production, that ending is the whole post.

## 9. Test Scenarios, Not Endpoints

[Karate]({{< relref "2026-03-16-fhir-testing-karate.md" >}}) stayed. What changed was what we test. Endpoint tests (does `POST /Patient` return 201) catch almost nothing interesting. Scenario tests (admit a patient, record observations, discharge, export, check the audit trail) catch the bugs that actually reach clinicians.

If your test suite reads like the CapabilityStatement, it's testing HAPI. Make it read like a clinical workflow, and it starts testing *your* system.

## 10. Your Sandbox Is Only as Good as Its Ugliest Patient

[Synthea and Flexporter]({{< relref "2026-03-07-orchestrating-fhir-sandboxes-synthea-flexporter.md" >}}) gave us realistic volume early, and I'd do it again. But synthetic patients are polite. They have complete records, valid codes, and no free-text surprises.

Real data is not polite. Use synthetic data for scale and shape, then deliberately add the ugly cases: missing identifiers, retired codes, duplicate patients, absurd dates. The bugs live in the tail, and Synthea doesn't generate the tail unless you ask it to.

## If I Started Again Tomorrow

The order I'd build it in, knowing what I know now:

1. Metrics and dashboards
2. Correlation IDs and structured logs
3. Authentication, then a real authorization model
4. Audit sink, with retention agreed up front
5. Terminology caching
6. Scenario tests against a deliberately ugly sandbox
7. Background job and IG change procedures
8. Dynamic scripting, last, and only with a release process around it

None of this is exotic. That's the point. HAPI gives you a very capable server out of the box. Running it in production is mostly about the boring things, in the right order, done before you need them.
