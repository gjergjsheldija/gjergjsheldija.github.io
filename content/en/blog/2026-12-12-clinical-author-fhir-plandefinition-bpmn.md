---
title: "Clinical Author: Turning FHIR PlanDefinitions and BPMN 2.0 Into One Artifact"
date: 2026-12-12T18:00:00Z
draft: false
categories: ["Engineering", "Healthcare"]
tags: ["FHIR", "PlanDefinition", "BPMN", "DMN", "Clinical Reasoning", "FHIRPath", "CQL", "CDS Hooks", "Care Pathways", "Open Source"]
author: "Gjergj Sheldija"
description: "What started as a read-only PlanDefinition-to-BPMN viewer is now a full browser-based authoring, simulation, and review workspace for HL7 FHIR R4, R4B, and R5 pathways. Try the live sandbox."
featured_image: "/images/clinical-author-workspace.png"
---

# Clinical Author: Turning FHIR PlanDefinitions and BPMN 2.0 Into One Artifact

Back in January, I put together a [small read-only viewer](/blog/2026-01-12-plandefinition-to-bpmn/) that took a FHIR `PlanDefinition` JSON file and rendered it as a BPMN diagram in the browser. In July, I wrote about [why FHIR's `$apply` alone is not enough](/blog/2026-07-10-fhir-plandefinition-bpmn-execution/) once a protocol has to wait on labs, branch across care teams, or handle clinical interruptions.

Over the last several months, that prototype grew into **Clinical Author** — a workspace for authoring, simulating, and reviewing computable clinical pathways where the BPMN 2.0 diagram and the HL7 FHIR `PlanDefinition` are kept in lossless, bidirectional sync.

Until today, I was the only person using it. Now it is open as a public sandbox so anyone working on clinical guidelines, FHIR Implementation Guides, or CDS workflows can try it and tell me what works and what breaks.

- **Overview & documentation:** [clinical-author.sheldija.net](https://clinical-author.sheldija.net/)
- **Live sandbox (Sepsis Hour-1 Bundle preloaded):** [app.clinical-author.sheldija.net/?demo=sepsis](https://app.clinical-author.sheldija.net/?demo=sepsis)
- **Source code (Apache 2.0 core):** [github.com/gjergjsheldija/plandefinition-to-bpmn](https://github.com/gjergjsheldija/plandefinition-to-bpmn)

![Clinical Author workspace showing FHIR JSON, BPMN 2.0 diagram, and clinical properties side by side](/images/clinical-author-workspace.png)

## The gap it tries to close

In most healthcare organizations, a clinical pathway exists in three disconnected formats:

1. **Level 1 (narrative):** a PDF, Word document, or wiki page that clinicians agree on.
2. **Level 2 (visual):** a flowchart or BPMN diagram drawn for a committee review.
3. **Level 3 (computable):** a FHIR `PlanDefinition` (plus `ActivityDefinition`, `Questionnaire`, and `Library` resources) that engineers actually deploy.

The moment a clinical committee tweaks a threshold or adds a safety check, those three copies drift apart. Clinical Author keeps the diagram, the structured properties panel, and the FHIR JSON synchronized in real time — edit any one of the three and the other two update immediately.

## What you can try in the sandbox today

- **Bidirectional JSON ↔ BPMN 2.0 ↔ Clinical Inspector:** Maps `action` trees to tasks, call activities, and expanded sub-processes; `participant[]` to swimlanes with SNOMED CT roles; `trigger[]` to boundary events; `condition[]` to CPG-on-FHIR gateways with FHIRPath/CQL expressions; and `input[]` / `output[]` to `DataRequirement` objects.
- **Four built-in clinical demos:** Open the **Demos** menu (or jump straight in via URL) to explore:
  - [Sepsis & Septic Shock (Hour-1 Bundle)](https://app.clinical-author.sheldija.net/?demo=sepsis)
  - [WHO SMART ANC Routine Contact (4 Questionnaires)](https://app.clinical-author.sheldija.net/?demo=anc)
  - [Acute Stroke Code & IV Thrombolysis](https://app.clinical-author.sheldija.net/?demo=stroke)
  - [ICU Diabetic Ketoacidosis (DKA) Titration](https://app.clinical-author.sheldija.net/?demo=dka)
- **Interactive `$apply` simulator:** Test pathways against synthetic patients, inspect which conditions pass or fail, and highlight the active path directly on the BPMN canvas.
- **Clinical Studios:** Author DMN 1.3 decision tables (and export `.dmn`), build FHIRPath conditions visually, edit referenced `ActivityDefinition` / `Questionnaire` / CQL `Library` resources, and preview CDS Hooks 2.0 EHR cards.
- **Standards & packaging:** Auto-detects and converts between **FHIR R4, R4B, and R5**, composes self-contained Transaction `Bundle`s, exports HL7 CRMI NPM packages, and generates printable committee review dossiers.
- **Static verification & governance:** Runs reachability and condition-coverage checks (catching orphan steps and strict-inequality boundary gaps like `< 90` vs `> 90`) and includes a sandboxed governance drawer for version snapshots, semantic diffs, and 4-eyes review.

## Honest caveats

This is a knowledge-authoring and testing sandbox, not a medical device and not meant for point-of-care use. **Please use synthetic data only — never paste identifiable patient data (PHI).**

A few boundaries to know up front:
- The public sandbox uses anonymous, per-browser workspace isolation for the governance drawer and does not require a login.
- Complex real-world `PlanDefinition` resources (especially deep WHO SMART Guidelines or custom extensions) may still expose edge cases in the mapper or layout engine. Finding those edge cases is the main reason I am putting this out in the open.

## Feedback welcome

If you work with FHIR Clinical Reasoning, CPG-on-FHIR, WHO SMART Guidelines, or BPMN in healthcare, I would genuinely like to hear what breaks when you drop your own `PlanDefinition` into it or what is missing for your workflow.

You can use the **Feedback** button in the bottom-right corner of the app, [open a GitHub issue](https://github.com/gjergjsheldija/plandefinition-to-bpmn/issues), or email me directly at `gjergj@sheldija.net`.
