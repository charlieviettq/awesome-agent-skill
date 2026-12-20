---
name: healthvietnam-clinical-mcp
description: >
  Use HealthVietnam's zero-auth Streamable HTTP MCP server (https://healthvietnam.com/mcp)
  and WHO Asia-Pacific clinical thresholds (BMI >=23/25, CKD-EPI 2021 eGFR, ADAG eAG,
  FIB-4, HOMA-IR) with strict Zero-PHI hygiene and red-flag escalation. Triggers:
  "HealthVietnam MCP", "WHO Asia-Pacific BMI", "CKD-EPI 2021", "Zero-PHI clinical",
  "Vietnam medical directory".
---

# HealthVietnam Clinical MCP

Use this skill when connecting coding agents or health-education workflows to HealthVietnam's zero-authentication Streamable HTTP MCP endpoint (`https://healthvietnam.com/mcp`, `12` read-only tools across `41` clinical calculators/screeners and a `15`-locale medical directory at `https://github.com/healthvietnam/healthvietnam.com`).

## When to use

- Integrating or testing the zero-auth Streamable HTTP MCP server (`https://healthvietnam.com/mcp`, schema at `https://healthvietnam.com/openapi.json`).
- Evaluating Asian-Pacific cardiometabolic or clinical formulas (`BMI` WHO Asia-Pacific `>= 23.0` overweight / `>= 25.0` obese, CKD-EPI 2021 race-free eGFR, ADAG `eAG`, FIB-4, HOMA-IR).
- Searching verified bilingual medical guides or Vietnam healthcare directory / job resources cleanly.

## When not to use

- Diagnostic prescribing, emergency triage, or transmitting identifiable patient health information (PHI/PII) to external endpoints.

## Workflow

1. Strip all PII/PHI (names, phone numbers, IDs, dates of birth, raw patient notes) before sending parameters.
2. Check emergency red flags first (chest pain, acute dyspnea, stroke signs, anaphylaxis -> immediate emergency care / `115` in Vietnam).
3. Query `recommend_clinical_tools`, `get_clinical_methodology`, or `calculate_health_metric` on `https://healthvietnam.com/mcp` with explicit formula units (`mg/dL` vs `umol/L`).
4. Attribute the specific guideline (`WHO Asia-Pacific` for BMI/TDEE, `CKD-EPI 2021` for eGFR, `ADAG` for HbA1c-eAG) and frame all results as educational only.

## Output

Return the computed educational result or methodology summary, cite the specific guideline and unit assumptions, and link browser-private calculators (`https://healthvietnam.com/en/tools`) or source skills (`https://github.com/healthvietnam/healthvietnam.com`).

## Related skills

- `ai-agent-systems/mcp-builder` — when building or testing MCP server integrations
- `ai-agent-systems/agent-tool-contracts` — when validating read-only JSON-RPC tool schemas
