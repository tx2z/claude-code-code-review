---
description: "[Internal] Review report template - use /code-review instead"
disable-model-invocation: true
---

# Code Review Report

**Date:** {{DATE}}
**Time:** {{TIME}}
**Reviewer:** Claude Code Multi-Perspective Review
**Project:** {{PROJECT_NAME}}
**Target:** {{REVIEW_TARGET}}
**Mode:** {{REVIEW_MODE}}

---

## Executive Summary

### Overall Assessment

{{OVERALL_ASSESSMENT}}

### Review Statistics

| Perspective | Critical | High | Medium | Low | Info | Total |
|-------------|----------|------|--------|-----|------|-------|
| Peer Developer (PEER01) | {{PEER_CRITICAL}} | {{PEER_HIGH}} | {{PEER_MEDIUM}} | {{PEER_LOW}} | {{PEER_INFO}} | {{PEER_TOTAL}} |
| Architect (ARCH01) | {{ARCH_CRITICAL}} | {{ARCH_HIGH}} | {{ARCH_MEDIUM}} | {{ARCH_LOW}} | {{ARCH_INFO}} | {{ARCH_TOTAL}} |
| Security (SEC01) | {{SEC_CRITICAL}} | {{SEC_HIGH}} | {{SEC_MEDIUM}} | {{SEC_LOW}} | {{SEC_INFO}} | {{SEC_TOTAL}} |
| Product (PROD01) | {{PROD_CRITICAL}} | {{PROD_HIGH}} | {{PROD_MEDIUM}} | {{PROD_LOW}} | {{PROD_INFO}} | {{PROD_TOTAL}} |
| CTO/Strategic (CTO01) | {{CTO_CRITICAL}} | {{CTO_HIGH}} | {{CTO_MEDIUM}} | {{CTO_LOW}} | {{CTO_INFO}} | {{CTO_TOTAL}} |
| **Total** | **{{TOTAL_CRITICAL}}** | **{{TOTAL_HIGH}}** | **{{TOTAL_MEDIUM}}** | **{{TOTAL_LOW}}** | **{{TOTAL_INFO}}** | **{{GRAND_TOTAL}}** |

### Severity Breakdown

```
Critical: {{TOTAL_CRITICAL}} ████████████ Must fix before merge
High:     {{TOTAL_HIGH}} ████████████ Should fix before merge
Medium:   {{TOTAL_MEDIUM}} ████████████ Plan for next sprint
Low:      {{TOTAL_LOW}} ████████████ Address when convenient
Info:     {{TOTAL_INFO}} ████████████ Informational only
```

### Key Concerns

1. {{KEY_CONCERN_1}}
2. {{KEY_CONCERN_2}}
3. {{KEY_CONCERN_3}}

### Verdict

{{VERDICT}} <!-- APPROVED / APPROVED_WITH_CONDITIONS / NEEDS_REVISION / REJECTED -->

{{#if VERDICT_CONDITIONS}}
**Conditions for approval:**
{{#each VERDICT_CONDITIONS}}
- [ ] {{this}}
{{/each}}
{{/if}}

---

## Critical Findings

> **Action Required:** These issues must be addressed before merging.

{{#CRITICAL_FINDINGS}}

### CRIT-{{INDEX}}: [{{PERSPECTIVE}}] {{TITLE}}

| Attribute | Value |
|-----------|-------|
| **Perspective** | {{PERSPECTIVE_NAME}} |
| **Category** | {{CATEGORY}} |
| **File** | `{{FILE_PATH}}:{{LINE_NUMBER}}` |
| **Severity** | Critical |

**Description:**
{{DESCRIPTION}}

**Impact:**
{{IMPACT}}

**Current Code:**
```{{LANGUAGE}}
{{CODE_SNIPPET}}
```

**Suggested Fix:**
{{SUGGESTION}}

```{{LANGUAGE}}
{{SUGGESTED_CODE}}
```

**Rationale:**
{{RATIONALE}}

{{#if REFERENCES}}
**References:**
{{#each REFERENCES}}
- {{this}}
{{/each}}
{{/if}}

---

{{/CRITICAL_FINDINGS}}

## High Priority Findings

> **Recommendation:** Address these findings before merging for best results.

{{#HIGH_FINDINGS}}

### HIGH-{{INDEX}}: [{{PERSPECTIVE}}] {{TITLE}}

| Attribute | Value |
|-----------|-------|
| **Perspective** | {{PERSPECTIVE_NAME}} |
| **Category** | {{CATEGORY}} |
| **File** | `{{FILE_PATH}}:{{LINE_NUMBER}}` |
| **Severity** | High |

**Description:**
{{DESCRIPTION}}

**Impact:**
{{IMPACT}}

**Current Code:**
```{{LANGUAGE}}
{{CODE_SNIPPET}}
```

**Suggested Fix:**
{{SUGGESTION}}

```{{LANGUAGE}}
{{SUGGESTED_CODE}}
```

---

{{/HIGH_FINDINGS}}

## Medium Priority Findings

> **Timeline:** Plan to address within the current sprint or next iteration.

{{#MEDIUM_FINDINGS}}

### MED-{{INDEX}}: [{{PERSPECTIVE}}] {{TITLE}}

- **File:** `{{FILE_PATH}}:{{LINE_NUMBER}}`
- **Category:** {{CATEGORY}}
- **Description:** {{DESCRIPTION}}
- **Suggestion:** {{SUGGESTION}}

{{/MEDIUM_FINDINGS}}

---

## Low Priority Findings

> **Timeline:** Address when convenient or during related work.

{{#LOW_FINDINGS}}
- **[{{PERSPECTIVE}}] {{TITLE}}** - `{{FILE_PATH}}:{{LINE_NUMBER}}`
  - {{DESCRIPTION}}
  - *Suggestion:* {{SUGGESTION}}

{{/LOW_FINDINGS}}

---

## Informational Notes

> These are observations, best practice suggestions, and considerations for future work.

{{#INFO_FINDINGS}}
- **[{{PERSPECTIVE}}]** {{TITLE}} - {{DESCRIPTION}}
{{/INFO_FINDINGS}}

---

## Perspective Summaries

### Peer Developer Perspective (PEER01)

**Code Quality Score:** {{PEER_SCORE}}/10

**Strengths:**
{{#each PEER_STRENGTHS}}
- {{this}}
{{/each}}

**Areas for Improvement:**
{{#each PEER_IMPROVEMENTS}}
- {{this}}
{{/each}}

**Top Recommendations:**
1. {{PEER_REC_1}}
2. {{PEER_REC_2}}
3. {{PEER_REC_3}}

---

### Software Architect Perspective (ARCH01)

**Architecture Score:** {{ARCH_SCORE}}/10

**Current Architecture:**
```mermaid
{{ARCH_CURRENT_DIAGRAM}}
```

**Strengths:**
{{#each ARCH_STRENGTHS}}
- {{this}}
{{/each}}

**Concerns:**
{{#each ARCH_CONCERNS}}
- {{this}}
{{/each}}

**Recommended Architecture Changes:**
```mermaid
{{ARCH_RECOMMENDED_DIAGRAM}}
```

**Top Recommendations:**
1. {{ARCH_REC_1}}
2. {{ARCH_REC_2}}
3. {{ARCH_REC_3}}

---

### Security Perspective (SEC01)

**Security Score:** {{SEC_SCORE}}/10

**OWASP Coverage:**

| Category | Status | Findings |
|----------|--------|----------|
| A01: Broken Access Control | {{A01_STATUS}} | {{A01_COUNT}} |
| A02: Cryptographic Failures | {{A02_STATUS}} | {{A02_COUNT}} |
| A03: Injection | {{A03_STATUS}} | {{A03_COUNT}} |
| A04: Insecure Design | {{A04_STATUS}} | {{A04_COUNT}} |
| A05: Security Misconfiguration | {{A05_STATUS}} | {{A05_COUNT}} |
| A06: Vulnerable Components | {{A06_STATUS}} | {{A06_COUNT}} |
| A07: Auth Failures | {{A07_STATUS}} | {{A07_COUNT}} |
| A08: Data Integrity | {{A08_STATUS}} | {{A08_COUNT}} |
| A09: Logging Failures | {{A09_STATUS}} | {{A09_COUNT}} |
| A10: SSRF | {{A10_STATUS}} | {{A10_COUNT}} |

**Top Security Recommendations:**
1. {{SEC_REC_1}}
2. {{SEC_REC_2}}
3. {{SEC_REC_3}}

---

### Product Perspective (PROD01)

**Product Readiness Score:** {{PROD_SCORE}}/10

**UX Assessment:**
- Loading States: {{LOADING_STATUS}}
- Error Handling: {{ERROR_STATUS}}
- Accessibility: {{A11Y_STATUS}}
- Internationalization: {{I18N_STATUS}}

**User Impact Assessment:**
{{USER_IMPACT_SUMMARY}}

**Top Product Recommendations:**
1. {{PROD_REC_1}}
2. {{PROD_REC_2}}
3. {{PROD_REC_3}}

---

### CTO/Strategic Perspective (CTO01)

**Strategic Alignment Score:** {{CTO_SCORE}}/10

**Strategic Assessment:**
- Technology Alignment: {{TECH_ALIGNMENT}}
- Maintainability: {{MAINTAINABILITY}}
- Cost Implications: {{COST_ASSESSMENT}}
- Compliance Status: {{COMPLIANCE_STATUS}}

**Risk Summary:**

| Risk Type | Level | Description |
|-----------|-------|-------------|
| Technical | {{TECH_RISK}} | {{TECH_RISK_DESC}} |
| Business | {{BIZ_RISK}} | {{BIZ_RISK_DESC}} |
| Operational | {{OPS_RISK}} | {{OPS_RISK_DESC}} |

**Top Strategic Recommendations:**
1. {{CTO_REC_1}}
2. {{CTO_REC_2}}
3. {{CTO_REC_3}}

---

## Recommended Actions

### Immediate (Before Merge)

{{#each IMMEDIATE_ACTIONS}}
- [ ] {{this}}
{{/each}}

### Short-term (This Sprint)

{{#each SHORTTERM_ACTIONS}}
- [ ] {{this}}
{{/each}}

### Medium-term (This Quarter)

{{#each MEDIUMTERM_ACTIONS}}
- [ ] {{this}}
{{/each}}

### Long-term (Future Consideration)

{{#each LONGTERM_ACTIONS}}
- [ ] {{this}}
{{/each}}

---

## Cross-Perspective Insights

### Issues Flagged by Multiple Perspectives

{{#CROSS_PERSPECTIVE_ISSUES}}

#### {{TITLE}}

| Perspective | Finding |
|-------------|---------|
{{#each PERSPECTIVES}}
| {{NAME}} | {{FINDING}} |
{{/each}}

**Unified Recommendation:** {{UNIFIED_RECOMMENDATION}}

{{/CROSS_PERSPECTIVE_ISSUES}}

---

## Appendix

### A. Review Metadata

| Property | Value |
|----------|-------|
| Review ID | {{REVIEW_ID}} |
| Started | {{START_TIME}} |
| Completed | {{END_TIME}} |
| Duration | {{DURATION}} |
| Files Analyzed | {{FILES_COUNT}} |
| Lines Analyzed | {{LINES_COUNT}} |

### B. Perspectives Run

| Perspective | Status | Findings | Duration |
|-------------|--------|----------|----------|
| PEER01 - Peer Developer | {{PEER_STATUS}} | {{PEER_TOTAL}} | {{PEER_DURATION}} |
| ARCH01 - Architect | {{ARCH_STATUS}} | {{ARCH_TOTAL}} | {{ARCH_DURATION}} |
| SEC01 - Security | {{SEC_STATUS}} | {{SEC_TOTAL}} | {{SEC_DURATION}} |
| PROD01 - Product | {{PROD_STATUS}} | {{PROD_TOTAL}} | {{PROD_DURATION}} |
| CTO01 - Strategic | {{CTO_STATUS}} | {{CTO_TOTAL}} | {{CTO_DURATION}} |

### C. Files Reviewed

**Source Files ({{SOURCE_COUNT}}):**
{{#each SOURCE_FILES}}
- `{{this}}`
{{/each}}

**Configuration Files ({{CONFIG_COUNT}}):**
{{#each CONFIG_FILES}}
- `{{this}}`
{{/each}}

**Test Files ({{TEST_COUNT}}):**
{{#each TEST_FILES}}
- `{{this}}`
{{/each}}

### D. Tech Stack Detected

| Category | Technology |
|----------|------------|
| Language | {{LANGUAGE}} |
| Framework | {{FRAMEWORK}} |
| ORM | {{ORM}} |
| Testing | {{TESTING}} |
| Infrastructure | {{INFRASTRUCTURE}} |

### E. Severity Definitions

| Severity | Description | Action |
|----------|-------------|--------|
| Critical | Major issue that blocks functionality, causes data loss, or creates severe security vulnerability | Must fix before merge |
| High | Significant issue affecting quality, security, or maintainability | Should fix before merge |
| Medium | Notable issue that should be addressed soon | Plan for current sprint |
| Low | Minor issue or improvement opportunity | Address when convenient |
| Info | Suggestion, observation, or best practice | No action required |

---

**Report Generated by Claude Code Multi-Perspective Review**

*For questions about specific findings, re-run `/code-review [perspective]` to focus on that area.*

*To apply suggested fixes interactively, re-run the review and choose "Review and apply fixes" at the end.*
