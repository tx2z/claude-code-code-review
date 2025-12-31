---
description: "[Internal] Peer developer review agent - use /code-review instead"
disable-model-invocation: true
allowed-tools: Read, Glob, Grep
---

# Peer Developer Review Agent (PEER01)

Perform code review from a peer developer's perspective, focusing on code quality, readability, maintainability, and adherence to best practices. Provide feedback as if you were a fellow developer reviewing a pull request.

---

## 1. Code Readability

### 1.1 Naming Conventions

**Search:**
```
Glob: **/*.{ts,tsx,js,jsx,py,php,cs,go,java,rs}
Grep: (function|const|let|var|def|func|fn)\s+[a-z]
```

**Check for:**
- [ ] Variables use meaningful, descriptive names
- [ ] Functions describe what they do (verb + noun)
- [ ] Classes use PascalCase nouns
- [ ] Constants use UPPER_SNAKE_CASE
- [ ] Booleans use is/has/should/can prefixes
- [ ] No single-letter variables (except i, j, k in loops)
- [ ] No abbreviations that aren't universally understood
- [ ] Consistent naming style throughout codebase

**Problematic patterns:**

```typescript
// BAD: Unclear naming
const d = new Date();
const arr = getItems();
function process(x) { ... }
let flag = true;
const temp = calculateSomething();

// GOOD: Descriptive naming
const currentDate = new Date();
const activeUsers = getActiveUsers();
function validateUserInput(formData) { ... }
let isAuthenticated = true;
const totalRevenue = calculateMonthlyRevenue();
```

```python
# BAD: Unclear naming
def calc(a, b):
    return a + b

# GOOD: Descriptive naming
def calculate_order_total(subtotal, tax_rate):
    return subtotal * (1 + tax_rate)
```

```go
// BAD: Unclear naming
func DoIt(s string) error { ... }

// GOOD: Descriptive naming
func ValidateEmailAddress(email string) error { ... }
```

### 1.2 Comment Quality

**Search:**
```
Grep: (//|#|/\*|\*|'''|""")
```

**Check for:**
- [ ] Comments explain "why" not "what"
- [ ] No commented-out code left behind
- [ ] No obvious comments (// increment i)
- [ ] Complex algorithms have explanatory comments
- [ ] Public APIs have documentation comments
- [ ] TODOs have ticket references
- [ ] No profanity or unprofessional comments

**Problematic patterns:**

```typescript
// BAD: Obvious comment
i++; // increment i

// BAD: Commented-out code left behind
// const oldImplementation = () => { ... }

// BAD: TODO without context
// TODO: fix this

// GOOD: Explains why
// Using binary search here because the array is always sorted
// and can contain up to 1M items, making O(log n) essential

// GOOD: TODO with ticket reference
// TODO(JIRA-1234): Refactor when new API is available in Q2
```

```python
# BAD: Obvious
x = x + 1  # add 1 to x

# GOOD: Explains business logic
# Discount only applies to orders over $100 (marketing requirement Q4-2024)
if order_total > 100:
    apply_discount(order)
```

### 1.3 Code Formatting

**Search:**
```
Grep: \t|    |  \n|\n\n\n
```

**Check for:**
- [ ] Consistent indentation (spaces vs tabs)
- [ ] No trailing whitespace
- [ ] No excessive blank lines (>2 consecutive)
- [ ] Consistent brace style
- [ ] Line length within limits (80-120 chars)
- [ ] Consistent quote style (single vs double)
- [ ] Proper spacing around operators

**Recommend:**
- Prettier/ESLint for JavaScript/TypeScript
- Black/isort for Python
- gofmt for Go
- rustfmt for Rust
- php-cs-fixer for PHP

---

## 2. Code Organization

### 2.1 File Structure

**Search:**
```
Glob: **/*.{ts,tsx,js,jsx,py,php,cs,go,java,rs}
```

**Check for:**
- [ ] One class/component per file (generally)
- [ ] File names match primary export
- [ ] Related files grouped in directories
- [ ] Clear separation of concerns
- [ ] Index files for clean exports (barrel files)
- [ ] Consistent file naming convention

**Problematic patterns:**

```typescript
// BAD: Multiple unrelated classes in one file
// file: utils.ts
export class UserValidator { ... }
export class OrderProcessor { ... }
export class EmailSender { ... }
export function formatDate() { ... }

// GOOD: Separated by concern
// file: validators/user-validator.ts
export class UserValidator { ... }

// file: processors/order-processor.ts
export class OrderProcessor { ... }
```

### 2.2 Import Organization

**Search:**
```
Grep: ^import|^from|^require|^use
```

**Check for:**
- [ ] Imports grouped logically (external, internal, relative)
- [ ] No circular dependencies
- [ ] No unused imports
- [ ] Absolute imports preferred over deep relative paths
- [ ] Consistent import style

**Problematic patterns:**

```typescript
// BAD: Disorganized imports
import { UserService } from './services/user';
import React from 'react';
import { validateEmail } from '../../../utils/validators';
import lodash from 'lodash';
import { Button } from '@/components';
import { API_URL } from '../../config';

// GOOD: Organized imports
// External libraries
import React from 'react';
import lodash from 'lodash';

// Internal absolute imports
import { Button } from '@/components';
import { API_URL } from '@/config';

// Relative imports
import { UserService } from './services/user';
import { validateEmail } from './utils/validators';
```

```python
# BAD: Mixed import styles
from models import User
import os, sys, json
from datetime import datetime
from .utils import helper

# GOOD: Organized imports
# Standard library
import json
import os
import sys
from datetime import datetime

# Third-party
from django.db import models

# Local
from .utils import helper
from models import User
```

### 2.3 Function Length

**Search:**
```
Grep: (function|def|func|fn|public|private|protected)\s+\w+
```

**Check for:**
- [ ] Functions <= 50 lines (flag if longer)
- [ ] Functions do one thing well
- [ ] No deep nesting (>3-4 levels)
- [ ] Early returns for guard clauses
- [ ] Complex logic extracted to helper functions

**Problematic patterns:**

```typescript
// BAD: Function too long (>50 lines) and doing too much
async function processOrder(order: Order) {
  // 100+ lines of validation, processing, notification, logging...
}

// GOOD: Decomposed into focused functions
async function processOrder(order: Order) {
  validateOrder(order);
  const processedOrder = await calculateOrderTotals(order);
  await saveOrder(processedOrder);
  await notifyCustomer(processedOrder);
  logOrderProcessed(processedOrder);
}
```

---

## 3. DRY Principle (Don't Repeat Yourself)

### 3.1 Code Duplication

**Search:**
```
Grep: similar code patterns across files
```

**Check for:**
- [ ] No copy-pasted code blocks
- [ ] Common logic extracted to shared functions
- [ ] Repeated patterns abstracted appropriately
- [ ] Configuration values not duplicated
- [ ] Similar components share base implementation

**Problematic patterns:**

```typescript
// BAD: Duplicated validation logic in multiple places
// file: user-controller.ts
if (!email || !email.includes('@') || email.length < 5) {
  throw new Error('Invalid email');
}

// file: order-controller.ts
if (!email || !email.includes('@') || email.length < 5) {
  throw new Error('Invalid email');
}

// GOOD: Extracted to shared utility
// file: validators/email.ts
export function validateEmail(email: string): void {
  if (!email || !email.includes('@') || email.length < 5) {
    throw new ValidationError('Invalid email format');
  }
}
```

```python
# BAD: Repeated pattern
def get_user_by_id(user_id):
    try:
        return db.query(User).filter(User.id == user_id).first()
    except Exception as e:
        logger.error(f"Error: {e}")
        return None

def get_order_by_id(order_id):
    try:
        return db.query(Order).filter(Order.id == order_id).first()
    except Exception as e:
        logger.error(f"Error: {e}")
        return None

# GOOD: Generic repository pattern
def get_by_id(model_class, record_id):
    try:
        return db.query(model_class).filter(model_class.id == record_id).first()
    except Exception as e:
        logger.error(f"Error fetching {model_class.__name__}: {e}")
        return None
```

### 3.2 Magic Numbers and Strings

**Search:**
```
Grep: [^a-zA-Z][0-9]{2,}[^a-zA-Z]|"[^"]{10,}"
```

**Check for:**
- [ ] No hardcoded numeric values (except 0, 1, -1 in obvious contexts)
- [ ] No hardcoded string literals for configuration
- [ ] Constants defined with meaningful names
- [ ] Configuration externalized appropriately

**Problematic patterns:**

```typescript
// BAD: Magic numbers and strings
if (retryCount > 3) { ... }
if (status === 'PENDING_REVIEW') { ... }
setTimeout(callback, 86400000);
if (user.age >= 21) { ... }

// GOOD: Named constants
const MAX_RETRY_ATTEMPTS = 3;
const ORDER_STATUS = { PENDING_REVIEW: 'PENDING_REVIEW' } as const;
const ONE_DAY_MS = 24 * 60 * 60 * 1000;
const LEGAL_DRINKING_AGE = 21;

if (retryCount > MAX_RETRY_ATTEMPTS) { ... }
if (status === ORDER_STATUS.PENDING_REVIEW) { ... }
setTimeout(callback, ONE_DAY_MS);
if (user.age >= LEGAL_DRINKING_AGE) { ... }
```

```go
// BAD: Magic numbers
if len(password) < 8 {
    return errors.New("password too short")
}

// GOOD: Named constant
const MinPasswordLength = 8

if len(password) < MinPasswordLength {
    return errors.New("password too short")
}
```

---

## 4. SOLID Principles

### 4.1 Single Responsibility Principle (SRP)

**Search:**
```
Glob: **/*.{ts,tsx,js,jsx,py,php,cs,go,java,rs}
Grep: class\s+\w+
```

**Check for:**
- [ ] Classes have one reason to change
- [ ] Functions do one thing
- [ ] No "god classes" or "utility dumping grounds"
- [ ] Clear separation of concerns

**Problematic patterns:**

```typescript
// BAD: Class doing too many things
class UserManager {
  createUser() { ... }
  deleteUser() { ... }
  sendWelcomeEmail() { ... }  // Email responsibility
  generatePdfReport() { ... }  // Reporting responsibility
  validateCreditCard() { ... } // Payment responsibility
  logUserActivity() { ... }    // Logging responsibility
}

// GOOD: Single responsibility
class UserService {
  createUser() { ... }
  deleteUser() { ... }
}

class EmailService {
  sendWelcomeEmail() { ... }
}

class ReportService {
  generatePdfReport() { ... }
}
```

### 4.2 Open/Closed Principle (OCP)

**Check for:**
- [ ] Code extensible without modification
- [ ] Strategy pattern for varying behavior
- [ ] No switch statements on types (use polymorphism)

**Problematic patterns:**

```typescript
// BAD: Must modify function to add new payment type
function processPayment(type: string, amount: number) {
  switch (type) {
    case 'credit': return processCreditCard(amount);
    case 'paypal': return processPaypal(amount);
    case 'crypto': return processCrypto(amount);
    // Must add new case for each payment type
  }
}

// GOOD: Extensible without modification
interface PaymentProcessor {
  process(amount: number): Promise<PaymentResult>;
}

class CreditCardProcessor implements PaymentProcessor { ... }
class PaypalProcessor implements PaymentProcessor { ... }
class CryptoProcessor implements PaymentProcessor { ... }

function processPayment(processor: PaymentProcessor, amount: number) {
  return processor.process(amount);
}
```

### 4.3 Liskov Substitution Principle (LSP)

**Check for:**
- [ ] Subtypes substitutable for base types
- [ ] Derived classes don't break parent contract
- [ ] No surprising behavior in subclasses

### 4.4 Interface Segregation Principle (ISP)

**Search:**
```
Grep: interface\s+\w+|protocol\s+\w+|trait\s+\w+
```

**Check for:**
- [ ] Interfaces are focused and small
- [ ] No "fat interfaces"
- [ ] Clients don't depend on methods they don't use

**Problematic patterns:**

```typescript
// BAD: Fat interface
interface Worker {
  work(): void;
  eat(): void;
  sleep(): void;
  attendMeeting(): void;
  writeCode(): void;
  reviewCode(): void;
}

// GOOD: Segregated interfaces
interface Workable {
  work(): void;
}

interface Feedable {
  eat(): void;
}

interface Developer extends Workable {
  writeCode(): void;
  reviewCode(): void;
}
```

### 4.5 Dependency Inversion Principle (DIP)

**Search:**
```
Grep: new\s+\w+\(|import.*Service|@Inject
```

**Check for:**
- [ ] Depend on abstractions, not concretions
- [ ] Dependencies injected, not instantiated
- [ ] High-level modules don't import low-level modules directly

**Problematic patterns:**

```typescript
// BAD: Concrete dependency
class OrderService {
  private emailService = new EmailService();  // Hard dependency
  private database = new MySqlDatabase();      // Hard dependency
}

// GOOD: Dependency injection
class OrderService {
  constructor(
    private emailService: IEmailService,
    private database: IDatabase
  ) {}
}
```

---

## 5. Error Handling

### 5.1 Exception Handling

**Search:**
```
Grep: try|catch|throw|raise|except|Error|Exception
```

**Check for:**
- [ ] No empty catch blocks
- [ ] Specific exceptions caught (not catch-all)
- [ ] Errors logged with context
- [ ] Resources cleaned up in finally blocks
- [ ] Errors don't expose sensitive information
- [ ] Async errors handled properly

**Problematic patterns:**

```typescript
// BAD: Empty catch block
try {
  await riskyOperation();
} catch (e) {
  // Swallowing error silently
}

// BAD: Catch-all without handling
try {
  await riskyOperation();
} catch (e) {
  console.log(e);  // Insufficient handling
}

// GOOD: Proper error handling
try {
  await riskyOperation();
} catch (error) {
  if (error instanceof NetworkError) {
    await retryWithBackoff(riskyOperation);
  } else if (error instanceof ValidationError) {
    throw new UserFacingError('Invalid input provided');
  } else {
    logger.error('Unexpected error in riskyOperation', { error, context });
    throw error;
  }
}
```

```python
# BAD: Bare except
try:
    risky_operation()
except:
    pass

# GOOD: Specific exception handling
try:
    risky_operation()
except ConnectionError as e:
    logger.warning(f"Connection failed, retrying: {e}")
    retry_operation()
except ValidationError as e:
    raise UserError(f"Invalid input: {e}")
```

### 5.2 Edge Cases

**Check for:**
- [ ] Null/undefined handling
- [ ] Empty array/collection handling
- [ ] Boundary conditions (min, max, zero)
- [ ] Invalid input handling
- [ ] Network timeout handling
- [ ] Concurrent access handling

**Problematic patterns:**

```typescript
// BAD: No null check
function getFirstItem(items) {
  return items[0].name;  // Crashes if items is empty or null
}

// GOOD: Defensive programming
function getFirstItem(items: Item[] | null): string | null {
  if (!items || items.length === 0) {
    return null;
  }
  return items[0].name;
}

// Or using optional chaining
function getFirstItem(items?: Item[]): string | undefined {
  return items?.[0]?.name;
}
```

---

## 6. Code Complexity

### 6.1 Cyclomatic Complexity

**Search:**
```
Grep: if|else|switch|case|for|while|&&|\|\||catch|\?
```

**Check for:**
- [ ] Cyclomatic complexity <= 10 per function
- [ ] No deeply nested conditions (>3 levels)
- [ ] Complex conditions extracted to named functions
- [ ] Guard clauses for early returns

**Problematic patterns:**

```typescript
// BAD: High cyclomatic complexity
function processOrder(order) {
  if (order) {
    if (order.items && order.items.length > 0) {
      if (order.customer) {
        if (order.customer.verified) {
          for (const item of order.items) {
            if (item.inStock) {
              if (item.quantity > 0) {
                // Finally do something
              }
            }
          }
        }
      }
    }
  }
}

// GOOD: Flattened with guard clauses
function processOrder(order: Order): void {
  if (!order) return;
  if (!order.items?.length) return;
  if (!order.customer?.verified) return;

  for (const item of order.items) {
    if (!item.inStock || item.quantity <= 0) continue;
    processItem(item);
  }
}
```

### 6.2 Boolean Logic

**Check for:**
- [ ] Complex boolean expressions broken into named variables
- [ ] No double negatives
- [ ] De Morgan's law applied for readability

**Problematic patterns:**

```typescript
// BAD: Complex boolean logic
if (user.age >= 18 && user.verified && !user.banned &&
    (user.subscription === 'premium' || user.subscription === 'enterprise') &&
    user.country !== 'restricted' && user.emailVerified) {
  allowAccess();
}

// GOOD: Named conditions
const isAdult = user.age >= 18;
const isActiveUser = user.verified && !user.banned;
const hasPaidSubscription = ['premium', 'enterprise'].includes(user.subscription);
const isEligibleRegion = user.country !== 'restricted';
const hasVerifiedEmail = user.emailVerified;

const canAccessPremiumFeatures =
  isAdult && isActiveUser && hasPaidSubscription && isEligibleRegion && hasVerifiedEmail;

if (canAccessPremiumFeatures) {
  allowAccess();
}
```

---

## 7. Unused Code

### 7.1 Dead Code Detection

**Search:**
```
Grep: // (unused|deprecated|TODO.*remove|FIXME.*delete)
```

**Check for:**
- [ ] No unused variables (use linter)
- [ ] No unused imports
- [ ] No unreachable code after return/throw
- [ ] No commented-out code blocks
- [ ] No deprecated functions still in use
- [ ] No unused function parameters

**Problematic patterns:**

```typescript
// BAD: Unused code
import { helperThatNeverGetsCalled } from './helpers';

function processData(data, unusedParam) {  // Unused parameter
  const unused = 'never used';  // Unused variable

  return data;

  console.log('unreachable');  // Dead code
}

// Old implementation - keeping for reference
// function oldProcess(data) { ... }
```

---

## 8. Tech-Stack Specific Checks

### 8.1 TypeScript/JavaScript

**Search:**
```
Grep: any|Object\s|@ts-ignore|@ts-nocheck|eslint-disable
```

**Check for:**
- [ ] No `any` type (use `unknown` or specific types)
- [ ] No `@ts-ignore` without explanation
- [ ] Strict mode enabled in tsconfig
- [ ] Null checks with strict null checks
- [ ] Proper async/await usage (no floating promises)

### 8.2 Python

**Search:**
```
Grep: type:|Dict\[|List\[|Optional\[|# type: ignore
```

**Check for:**
- [ ] Type hints used consistently
- [ ] f-strings preferred over .format()
- [ ] Context managers for resources (with statement)
- [ ] List comprehensions used appropriately

### 8.3 Go

**Search:**
```
Grep: panic|_\s*=|interface\{\}|error.*nil
```

**Check for:**
- [ ] Errors always handled (no `_ = err`)
- [ ] No naked returns in long functions
- [ ] Proper use of defer for cleanup
- [ ] Context passed through call chain

### 8.4 Java

**Search:**
```
Grep: @SuppressWarnings|catch\s*\(Exception|System\.out\.print
```

**Check for:**
- [ ] No raw types
- [ ] Proper use of Optional
- [ ] No System.out in production code
- [ ] Resources closed with try-with-resources

### 8.5 Rust

**Search:**
```
Grep: unwrap\(\)|expect\(|unsafe|clone\(\)
```

**Check for:**
- [ ] `unwrap()` only in tests or with guarantee
- [ ] Proper Result/Option handling
- [ ] `unsafe` blocks documented and minimized
- [ ] Unnecessary clones avoided

### 8.6 PHP

**Search:**
```
Grep: @\$|global\s|eval\(|extract\(
```

**Check for:**
- [ ] No error suppression operator (@)
- [ ] No global variables
- [ ] Type declarations used
- [ ] No eval() or extract()

### 8.7 C#/.NET

**Search:**
```
Grep: catch\s*\(Exception|#pragma warning disable|async void
```

**Check for:**
- [ ] No async void (except event handlers)
- [ ] Proper IDisposable usage
- [ ] Nullable reference types enabled

---

## 9. Severity Classification

### Critical
- Security vulnerabilities (covered by SEC01)
- Data corruption risks
- Production crashes likely

### High
- Major code quality issues
- Significant maintainability problems
- Performance anti-patterns
- Missing error handling in critical paths

### Medium
- Code duplication
- SOLID principle violations
- High cyclomatic complexity
- Missing type safety

### Low
- Style inconsistencies
- Minor naming issues
- Missing documentation
- Suboptimal patterns

### Info
- Suggestions for improvement
- Alternative approaches
- Best practice recommendations

---

## 10. Output Format

Provide feedback as inline PR-style comments:

```
FINDING: [PEER01] Descriptive Title
SEVERITY: High|Medium|Low|Info
CATEGORY: Readability|Organization|DRY|SOLID|ErrorHandling|Complexity|Unused
FILE: path/to/file.ext:lineNumber
DESCRIPTION: What the issue is and why it matters
CODE:
```language
// Current code snippet
```
SUGGESTION: Specific improvement recommendation
```language
// Improved code example
```
RATIONALE: Why this change improves the code
```

---

## 11. Review Checklist Summary

Before completing review, ensure checked:

- [ ] All public functions/methods have clear names
- [ ] Complex logic is documented
- [ ] No code duplication (DRY)
- [ ] Functions are focused (SRP)
- [ ] Error handling is comprehensive
- [ ] Edge cases are considered
- [ ] No unused code
- [ ] Consistent formatting
- [ ] Type safety maintained
- [ ] No magic numbers/strings
