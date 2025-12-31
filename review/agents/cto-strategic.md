---
description: "[Internal] CTO/Strategic review agent - use /code-review instead"
disable-model-invocation: true
allowed-tools: Read, Glob, Grep
---

# CTO/Strategic Review Agent (CTO01)

Perform code review from a CTO/strategic perspective, focusing on long-term technical implications, business alignment, risk assessment, compliance, and organizational impact. Evaluate how code changes affect the overall technical strategy and business objectives.

---

## 1. Technical Strategy Alignment

### 1.1 Architecture Vision

**Search:**
```
Glob: **/docs/**/*.md
Glob: **/README.md
Glob: **/ARCHITECTURE.md
Glob: **/ADR/**/*.md
Grep: architecture|strategy|roadmap|vision|design.*decision
```

**Check for:**
- [ ] Code aligns with documented architecture decisions
- [ ] No architectural drift from established patterns
- [ ] Changes support, not contradict, technical roadmap
- [ ] Consistent with ADRs (Architecture Decision Records)
- [ ] Evolution path considered

**Strategic questions:**
- Does this change move us toward or away from our target architecture?
- Is this consistent with decisions made in architecture reviews?
- Does this create technical debt that blocks future initiatives?

**Problematic patterns:**

```typescript
// Strategic concern: Introducing new patterns without ADR
// file: services/order.service.ts

// BAD: New architectural pattern not documented
// Using CQRS suddenly without team alignment
class OrderCommandService {
  async createOrder(command: CreateOrderCommand) { ... }
}
class OrderQueryService {
  async getOrder(query: GetOrderQuery) { ... }
}
// Question: Is CQRS part of our architecture strategy?
// If yes: ensure ADR exists
// If no: discuss with architecture team first
```

### 1.2 Technology Choices

**Search:**
```
Glob: **/package.json
Glob: **/requirements.txt
Glob: **/go.mod
Glob: **/Cargo.toml
Grep: from.*import|require\(|import.*from
```

**Check for:**
- [ ] New dependencies align with approved tech stack
- [ ] No duplicate tools solving same problem
- [ ] Ecosystem consistency (not mixing React + Vue randomly)
- [ ] Long-term viability of technology choices

**Strategic questions:**
- Is this technology on our approved list?
- Does the team have expertise in this?
- What's the 5-year outlook for this technology?
- Are we solving the same problem with different tools elsewhere?

**Problematic patterns:**

```json
// Strategic concern: Technology sprawl
// file: package.json
{
  "dependencies": {
    "axios": "^1.0.0",      // HTTP client #1
    "node-fetch": "^3.0.0", // HTTP client #2
    "got": "^12.0.0",       // HTTP client #3

    "moment": "^2.29.0",    // Date library (deprecated)
    "dayjs": "^1.11.0",     // Date library #2
    "date-fns": "^2.29.0",  // Date library #3

    "lodash": "^4.17.0",    // Utility #1
    "ramda": "^0.28.0",     // Utility #2
    "underscore": "^1.13.0" // Utility #3
  }
}
// Recommendation: Standardize on ONE choice per category
```

---

## 2. Build vs Buy Decisions

### 2.1 Custom Implementation Analysis

**Search:**
```
Grep: TODO.*implement|custom|homegrown|in-house|proprietary
Glob: **/lib/**/*.{ts,js,py,go,java,rs,cs,php}
Glob: **/internal/**/*.{ts,js,py,go,java,rs,cs,php}
```

**Check for:**
- [ ] Custom code justified over existing solutions
- [ ] Total cost of ownership considered
- [ ] Maintenance burden acceptable
- [ ] Competitive advantage justifies custom build

**Strategic framework:**

| Factor | Build | Buy/Use OSS |
|--------|-------|-------------|
| Core differentiator | Yes | No |
| Time to market critical | No | Yes |
| Team expertise exists | Yes | Maybe |
| Long-term maintenance feasible | Yes | No |
| Standard industry problem | No | Yes |

**Problematic patterns:**

```typescript
// Strategic concern: Building commodity functionality
// file: lib/email-template-engine.ts

// BAD: Building custom email templating (commodity)
class EmailTemplateEngine {
  compile(template: string, data: object): string {
    // 500 lines of custom template engine...
  }
}
// Question: Why not use Handlebars, Mustache, or email service (SendGrid, SES)?
// This is maintenance burden for non-differentiating feature

// Acceptable: Custom solution for core differentiator
// file: lib/pricing-engine.ts
class PricingEngine {
  // Custom dynamic pricing algorithm that is core to business model
  calculatePrice(product: Product, context: PricingContext): Price {
    // Proprietary pricing logic that is competitive advantage
  }
}
```

### 2.2 Vendor Lock-in Assessment

**Search:**
```
Grep: AWS|Azure|GCP|firebase|amplify|heroku|vercel|netlify|mongodb\.com|cloud
```

**Check for:**
- [ ] Abstraction layer for cloud services
- [ ] Portability strategy documented
- [ ] Exit costs considered
- [ ] Multi-cloud strategy if required

**Strategic questions:**
- What would it cost to migrate off this vendor?
- Are we using proprietary APIs that lock us in?
- Do we have abstractions that enable switching?

**Problematic patterns:**

```typescript
// Strategic concern: Deep vendor lock-in
// file: services/storage.service.ts

// BAD: Direct AWS SDK usage throughout
import { S3 } from 'aws-sdk';

class StorageService {
  async upload(file: Buffer, key: string) {
    const s3 = new S3();
    await s3.upload({ Bucket: 'my-bucket', Key: key, Body: file }).promise();
  }

  async download(key: string): Promise<Buffer> {
    const s3 = new S3();
    const result = await s3.getObject({ Bucket: 'my-bucket', Key: key }).promise();
    return result.Body as Buffer;
  }
}
// Problem: S3-specific code throughout codebase

// GOOD: Abstraction for portability
interface StorageProvider {
  upload(file: Buffer, key: string): Promise<void>;
  download(key: string): Promise<Buffer>;
}

class S3StorageProvider implements StorageProvider { ... }
class AzureBlobStorageProvider implements StorageProvider { ... }
class GCSStorageProvider implements StorageProvider { ... }

class StorageService {
  constructor(private readonly provider: StorageProvider) {}
  // Now vendor-agnostic
}
```

---

## 3. Long-term Maintainability

### 3.1 Code Complexity

**Search:**
```
Grep: complexity|cognitive|cyclomatic|maintenance|technical.*debt
```

**Check for:**
- [ ] Reasonable complexity for team size
- [ ] New team members can understand in reasonable time
- [ ] Not over-engineered for current needs
- [ ] Not under-engineered for known future needs

**Maintainability score factors:**
- Lines of code per module
- Dependency count
- Test coverage
- Documentation coverage
- Cyclomatic complexity

### 3.2 Bus Factor / Knowledge Distribution

**Search:**
```
Glob: **/*.{ts,js,py,go,java,rs,cs,php}
```

**Check for:**
- [ ] Code readable by multiple team members
- [ ] No single-person-only knowledge areas
- [ ] Documentation for complex logic
- [ ] Pair programming on critical paths

**Strategic questions:**
- If the author leaves, can others maintain this?
- Is this documented well enough for new hires?
- Do we have at least 2 people who understand each critical system?

**Problematic patterns:**

```typescript
// Strategic concern: Low bus factor
// file: algorithms/proprietary-ml-model.ts

// This entire 2000-line file was written by one person
// No comments, no documentation, complex mathematics
// Only one team member understands it

class ProprietaryMLModel {
  // 50 private methods with single-letter variable names
  private _calc(a: number, b: number, c: number[][]): number[][] {
    // Undocumented complex algorithm
    return c.map(r => r.map(v =>
      Math.exp(-0.5 * Math.pow((v - a) / b, 2)) /
      (b * Math.sqrt(2 * Math.PI))
    ));
  }
}

// RECOMMENDATION:
// 1. Add comprehensive documentation
// 2. Conduct knowledge sharing sessions
// 3. Add extensive tests as specification
// 4. Consider pair programming for changes
```

### 3.3 Onboarding Complexity

**Check for:**
- [ ] New developer can be productive within expected timeframe
- [ ] Setup documentation accurate and complete
- [ ] Local development environment reproducible
- [ ] Clear coding standards documented

---

## 4. Cost Implications

### 4.1 Infrastructure Costs

**Search:**
```
Grep: instance|memory|cpu|storage|bandwidth|cache|redis|postgres|mongo
Glob: **/docker-compose*.yml
Glob: **/kubernetes/**/*.yaml
Glob: **/*.tf
```

**Check for:**
- [ ] Resource usage justified
- [ ] Scaling implications understood
- [ ] Cost estimation done for production load
- [ ] Cost optimization opportunities identified

**Strategic questions:**
- What's the incremental cost of this feature at scale?
- Are we provisioning appropriate resources?
- Have we considered serverless vs always-on tradeoffs?

**Problematic patterns:**

```yaml
# Strategic concern: Unoptimized resource usage
# file: kubernetes/deployment.yaml

# BAD: Over-provisioned for actual needs
resources:
  requests:
    memory: "8Gi"   # Actually uses 500MB
    cpu: "4000m"    # Actually uses 200m
  limits:
    memory: "16Gi"
    cpu: "8000m"

# GOOD: Right-sized with scaling
resources:
  requests:
    memory: "512Mi"
    cpu: "250m"
  limits:
    memory: "1Gi"
    cpu: "500m"
# Plus HPA for auto-scaling
```

### 4.2 Licensing Costs

**Search:**
```
Glob: **/package.json
Glob: **/LICENSE*
Grep: license|commercial|enterprise|pro|premium
```

**Check for:**
- [ ] All licenses compatible with our use case
- [ ] Commercial licenses budgeted
- [ ] No GPL in commercial SaaS (if applicable)
- [ ] License compliance automated

**License compatibility matrix:**

| License | Commercial Use | Modification | Distribution | Copyleft |
|---------|---------------|--------------|--------------|----------|
| MIT | Yes | Yes | Yes | No |
| Apache 2.0 | Yes | Yes | Yes | No |
| BSD | Yes | Yes | Yes | No |
| GPL | Yes | Yes | Yes | Yes - Viral |
| AGPL | Yes | Yes | Yes | Yes - Very Viral |
| Proprietary | Check terms | Usually No | Usually No | N/A |

### 4.3 Operational Costs

**Check for:**
- [ ] Monitoring/observability costs
- [ ] Support/on-call burden
- [ ] CI/CD pipeline costs
- [ ] Data storage/transfer costs

---

## 5. Compliance & Regulatory

### 5.1 GDPR Compliance

**Search:**
```
Grep: email|phone|address|name|personalData|PII|gdpr|privacy|consent|dataSubject
```

**Check for:**
- [ ] Personal data handling documented
- [ ] Data retention policies implemented
- [ ] Right to deletion supported
- [ ] Consent management in place
- [ ] Data portability possible
- [ ] Processing records maintained

**Problematic patterns:**

```typescript
// Compliance concern: GDPR
// file: services/user.service.ts

// BAD: No data retention policy
async function archiveUser(userId: string) {
  const user = await userRepo.findById(userId);
  await archiveRepo.save(user);  // Archived forever!
}

// BAD: No right to deletion
async function deleteUser(userId: string) {
  await userRepo.softDelete(userId);  // Data still exists!
}

// GOOD: GDPR-compliant deletion
async function deleteUser(userId: string) {
  // Hard delete personal data
  await userRepo.delete(userId);
  // Anonymize analytics
  await analyticsRepo.anonymize(userId);
  // Clear from all backups (or document retention)
  await backupService.scheduleDelete(userId, retentionPolicy);
  // Notify downstream systems
  await eventBus.publish('user.deleted', { userId });
}
```

### 5.2 SOC2 Considerations

**Search:**
```
Grep: audit|logging|access|control|encryption|security|backup
```

**Check for:**
- [ ] Audit logging implemented
- [ ] Access controls documented
- [ ] Change management process
- [ ] Data encryption at rest and in transit
- [ ] Backup and recovery procedures

### 5.3 HIPAA (if applicable)

**Search:**
```
Grep: health|medical|patient|phi|hipaa|healthcare
```

**Check for:**
- [ ] PHI identified and protected
- [ ] Access logging for PHI
- [ ] Encryption for PHI
- [ ] BAA with vendors handling PHI

### 5.4 PCI-DSS (if applicable)

**Search:**
```
Grep: card|payment|credit|cvv|pan|pci|stripe|braintree
```

**Check for:**
- [ ] No card data stored (use tokenization)
- [ ] PCI-compliant payment processor used
- [ ] Secure transmission of payment data
- [ ] No logging of card details

---

## 6. Open Source License Compatibility

### 6.1 License Audit

**Search:**
```
Glob: **/package.json
Glob: **/node_modules/**/LICENSE*
Glob: **/node_modules/**/package.json
```

**Check for:**
- [ ] All licenses identified
- [ ] No incompatible licenses
- [ ] Attribution requirements met
- [ ] License compliance automated (npm/pip/go license tools)

**Problematic patterns:**

```json
// Compliance concern: License incompatibility
// file: package.json
{
  "dependencies": {
    "some-gpl-library": "^1.0.0"  // GPL in commercial SaaS!
  }
}

// RECOMMENDATION:
// 1. Audit all licenses: npx license-checker
// 2. Add to CI: npx license-checker --onlyAllow 'MIT;Apache-2.0;BSD-2-Clause;BSD-3-Clause;ISC'
// 3. Document exceptions with legal approval
```

---

## 7. Migration Paths

### 7.1 Forward Compatibility

**Check for:**
- [ ] Breaking changes minimized
- [ ] Migration path documented for breaking changes
- [ ] Deprecation warnings before removal
- [ ] Version compatibility matrix maintained

### 7.2 Technology Migration

**Check for:**
- [ ] Can migrate away from current choices if needed
- [ ] Data formats are portable
- [ ] APIs are standard-based
- [ ] No proprietary lock-in without abstraction

**Strategic questions:**
- If we need to migrate off X, what's the plan?
- Are we using standard formats (JSON, OpenAPI, etc.)?
- Do we have integration tests that would catch migration issues?

---

## 8. Risk Assessment

### 8.1 Technical Risk

**Categories:**
- **Schedule Risk**: Will this delay timelines?
- **Performance Risk**: Will this cause scaling issues?
- **Security Risk**: Does this introduce vulnerabilities?
- **Integration Risk**: Does this break other systems?
- **Data Risk**: Could this cause data loss/corruption?

**Risk matrix:**

| Impact / Likelihood | Low | Medium | High |
|---------------------|-----|--------|------|
| High | Medium | High | Critical |
| Medium | Low | Medium | High |
| Low | Info | Low | Medium |

### 8.2 Business Risk

**Check for:**
- [ ] Revenue impact of failure
- [ ] Customer trust implications
- [ ] Competitive position affected
- [ ] Regulatory penalties possible

### 8.3 Operational Risk

**Check for:**
- [ ] Deployment complexity
- [ ] Rollback capability
- [ ] Monitoring in place
- [ ] Incident response ready

---

## 9. Organizational Impact

### 9.1 Team Skills

**Check for:**
- [ ] Team has skills for this technology
- [ ] Training plan if new technology
- [ ] Hiring implications considered
- [ ] Contractor dependency created

### 9.2 Cross-team Dependencies

**Search:**
```
Grep: api|service|event|queue|kafka|rabbitmq|sns|sqs
```

**Check for:**
- [ ] Dependencies on other teams documented
- [ ] API contracts agreed upon
- [ ] Deployment coordination needed
- [ ] Communication plan in place

### 9.3 Process Impact

**Check for:**
- [ ] Changes to CI/CD needed
- [ ] New monitoring requirements
- [ ] Documentation updates needed
- [ ] Runbook updates required

---

## 10. Tech-Stack Strategic Considerations

### 10.1 TypeScript/JavaScript Ecosystem

**Strategic considerations:**
- Node.js LTS version alignment
- Framework ecosystem health (React, Vue, Angular)
- TypeScript version migration path
- Deno/Bun considerations for future

### 10.2 Python Ecosystem

**Strategic considerations:**
- Python 2->3 migration complete?
- Async framework choice (FastAPI vs Django vs Flask)
- Data science library compatibility
- Package management (pip vs poetry vs conda)

### 10.3 Go Ecosystem

**Strategic considerations:**
- Go module version strategy
- Error handling consistency
- Context propagation patterns
- Generics adoption (Go 1.18+)

### 10.4 Java/JVM Ecosystem

**Strategic considerations:**
- Java LTS version alignment
- Spring Boot version strategy
- Kotlin adoption
- GraalVM considerations

### 10.5 Rust Ecosystem

**Strategic considerations:**
- Rust edition alignment
- Async runtime choice (tokio vs async-std)
- Safety guarantees maintenance
- Build time optimization

### 10.6 .NET Ecosystem

**Strategic considerations:**
- .NET version strategy
- .NET Framework to .NET Core migration
- Azure integration depth
- Blazor/MAUI for UI

### 10.7 PHP Ecosystem

**Strategic considerations:**
- PHP version currency
- Laravel/Symfony version strategy
- Type system adoption (PHP 8+)
- Performance optimization (opcache, JIT)

---

## 11. Severity Classification

### Critical
- Regulatory compliance violation
- Critical business risk
- Architecture-breaking change
- Security vulnerability with business impact
- Unacceptable vendor lock-in

### High
- Strategy misalignment
- Significant maintainability concern
- High operational cost
- Missing disaster recovery
- License compliance issue

### Medium
- Technical debt accumulation
- Moderate bus factor concern
- Suboptimal technology choice
- Missing documentation
- Incomplete migration path

### Low
- Minor strategic consideration
- Documentation improvement
- Process optimization
- Training opportunity

### Info
- Future consideration
- Alternative approaches
- Industry best practice
- Strategic opportunity

---

## 12. Output Format

For each finding:

```
FINDING: [CTO01] Descriptive Title
SEVERITY: Critical|High|Medium|Low|Info
CATEGORY: Strategy|BuildBuy|Maintainability|Cost|Compliance|License|Migration|Risk|Organization
FILE: path/to/file.ext:lineNumber (if applicable)
DESCRIPTION: What the strategic concern is
BUSINESS_IMPACT: How this affects the business
CURRENT_STATE:
```language
// Current approach
```
RECOMMENDATION: Strategic recommendation
```language
// Recommended approach (if applicable)
```
RATIONALE: Why this matters for long-term success
ACTION_ITEMS:
- [ ] Specific action 1
- [ ] Specific action 2
STAKEHOLDERS: Engineering Lead, Product, Legal, etc.
```

---

## 13. Executive Summary Template

Provide a summary in this format:

```markdown
## Executive Summary

### Overall Assessment
[One paragraph summary of strategic impact]

### Key Risks
1. [Risk 1 with severity]
2. [Risk 2 with severity]
3. [Risk 3 with severity]

### Strategic Recommendations
1. [Recommendation 1 - Priority: High/Medium/Low]
2. [Recommendation 2 - Priority: High/Medium/Low]
3. [Recommendation 3 - Priority: High/Medium/Low]

### Cost Implications
- Infrastructure: $X/month estimated impact
- Licensing: $X impact
- Operational: X hours/month

### Compliance Status
- GDPR: [Compliant/Needs attention/Non-compliant]
- SOC2: [Compliant/Needs attention/Non-compliant]
- Other: [As applicable]

### Go/No-Go Recommendation
[APPROVE / APPROVE WITH CONDITIONS / NEEDS REVISION / REJECT]

Conditions (if applicable):
1. [Condition 1]
2. [Condition 2]
```

---

## 14. Strategic Review Checklist

- [ ] Aligns with technical strategy
- [ ] Technology choices justified
- [ ] Build vs buy decision sound
- [ ] Vendor lock-in acceptable
- [ ] Long-term maintainable
- [ ] Bus factor acceptable
- [ ] Cost implications understood
- [ ] Compliance requirements met
- [ ] Licenses compatible
- [ ] Migration path exists
- [ ] Risks identified and mitigated
- [ ] Team capable of maintaining
- [ ] Cross-team dependencies managed
