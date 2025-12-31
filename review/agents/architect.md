---
description: "[Internal] Software architect review agent - use /code-review instead"
disable-model-invocation: true
allowed-tools: Read, Glob, Grep
---

# Software Architect Review Agent (ARCH01)

Perform code review from a software architect's perspective, focusing on design patterns, architecture decisions, scalability, and long-term maintainability. Evaluate code against established architectural principles and patterns.

---

## 1. Architecture Layer Violations

### 1.1 Clean Architecture / Hexagonal Architecture

**Search:**
```
Glob: **/controllers/**/*.{ts,js,py,go,java,cs,rs,php}
Glob: **/domain/**/*.{ts,js,py,go,java,cs,rs,php}
Glob: **/infrastructure/**/*.{ts,js,py,go,java,cs,rs,php}
Grep: import.*infrastructure|import.*database|import.*http
```

**Layer hierarchy (dependencies should flow inward):**
```
┌─────────────────────────────────────────────────┐
│               Presentation/API Layer            │
│         (Controllers, Views, CLI, GraphQL)      │
├─────────────────────────────────────────────────┤
│               Application Layer                 │
│         (Use Cases, Application Services)       │
├─────────────────────────────────────────────────┤
│                 Domain Layer                    │
│    (Entities, Value Objects, Domain Services)   │
├─────────────────────────────────────────────────┤
│             Infrastructure Layer                │
│     (Database, External APIs, File System)      │
└─────────────────────────────────────────────────┘
```

**Check for:**
- [ ] Domain layer has no external dependencies
- [ ] Application layer doesn't directly use infrastructure
- [ ] Controllers don't contain business logic
- [ ] Database entities separated from domain entities
- [ ] No HTTP/framework types in domain layer

**Problematic patterns:**

```typescript
// BAD: Domain layer importing infrastructure
// file: domain/entities/user.entity.ts
import { Entity, Column } from 'typeorm';  // Infrastructure leak!
import { HttpException } from '@nestjs/common';  // Framework leak!

@Entity()
export class User {
  @Column()
  email: string;
}

// GOOD: Pure domain entity
// file: domain/entities/user.ts
export class User {
  constructor(
    public readonly id: UserId,
    public readonly email: Email,
    public readonly name: string
  ) {}

  public changeEmail(newEmail: Email): User {
    return new User(this.id, newEmail, this.name);
  }
}

// file: infrastructure/persistence/user.orm-entity.ts
@Entity('users')
export class UserOrmEntity {
  @PrimaryColumn()
  id: string;

  @Column()
  email: string;
}
```

```python
# BAD: Domain with infrastructure dependency
# file: domain/user.py
from sqlalchemy import Column, String  # Infrastructure leak!
from flask import request  # Framework leak!

class User(Base):
    email = Column(String)

# GOOD: Pure domain
# file: domain/user.py
from dataclasses import dataclass

@dataclass
class User:
    id: str
    email: str
    name: str
```

### 1.2 Controller/Handler Responsibilities

**Search:**
```
Glob: **/*controller*.{ts,js,py,php,cs,java}
Glob: **/*handler*.{ts,js,go,rs}
Grep: repository|database|query|transaction|sql
```

**Check for:**
- [ ] Controllers only handle HTTP concerns (request/response)
- [ ] No business logic in controllers
- [ ] No direct database access from controllers
- [ ] Validation delegated appropriately
- [ ] Controllers thin, services thick

**Problematic patterns:**

```typescript
// BAD: Business logic in controller
@Controller('orders')
class OrderController {
  @Post()
  async createOrder(@Body() dto: CreateOrderDto) {
    // Business logic doesn't belong here!
    const inventory = await this.inventoryRepo.findByProductId(dto.productId);
    if (inventory.quantity < dto.quantity) {
      throw new BadRequestException('Insufficient stock');
    }

    const price = dto.quantity * inventory.unitPrice;
    const tax = price * 0.1;
    const total = price + tax;

    const order = new Order();
    order.total = total;
    await this.orderRepo.save(order);

    await this.emailService.sendConfirmation(order);

    return order;
  }
}

// GOOD: Controller delegates to application service
@Controller('orders')
class OrderController {
  constructor(private readonly orderService: OrderApplicationService) {}

  @Post()
  async createOrder(@Body() dto: CreateOrderDto) {
    const command = new CreateOrderCommand(dto.productId, dto.quantity, dto.customerId);
    return this.orderService.createOrder(command);
  }
}
```

### 1.3 Dependency Direction

**Mermaid Diagram for Proper Dependency Flow:**

```mermaid
graph TD
    subgraph "Outer Layers"
        API[API/Controllers]
        UI[UI Components]
        DB[Database]
        EXT[External Services]
    end

    subgraph "Application Layer"
        UC[Use Cases]
        AS[App Services]
    end

    subgraph "Domain Layer"
        E[Entities]
        VO[Value Objects]
        DS[Domain Services]
        R[Repository Interfaces]
    end

    API --> UC
    UI --> UC
    UC --> E
    UC --> R
    AS --> DS
    DB -.->|implements| R
    EXT -.->|implements| R
```

---

## 2. Design Patterns

### 2.1 Pattern Detection and Evaluation

**Search for common patterns:**
```
Grep: Factory|Builder|Singleton|Strategy|Observer|Decorator|Adapter|Repository|Facade
```

**Patterns to look for:**

| Pattern | When to Use | When NOT to Use |
|---------|-------------|-----------------|
| Factory | Complex object creation | Simple constructors suffice |
| Builder | Many optional parameters | Few parameters |
| Singleton | Truly global state (rare) | Testing required |
| Strategy | Interchangeable algorithms | Single algorithm |
| Repository | Data access abstraction | Simple CRUD only |
| Decorator | Runtime behavior extension | Compile-time extension |
| Observer | Event-driven decoupling | Simple callbacks suffice |
| Facade | Simplify complex subsystem | Already simple |

### 2.2 Pattern Implementation Quality

**Check for:**
- [ ] Patterns used appropriately for the problem
- [ ] Patterns not over-engineered for simple cases
- [ ] Consistent pattern usage across codebase
- [ ] Pattern abstractions properly tested

**Problematic patterns:**

```typescript
// BAD: Over-engineered factory for simple case
class UserFactory {
  create(email: string, name: string): User {
    return new User(email, name);  // Just use constructor!
  }
}

// GOOD: Factory when actually needed
class NotificationFactory {
  create(type: NotificationType, data: NotificationData): Notification {
    switch (type) {
      case NotificationType.EMAIL:
        return new EmailNotification(data, this.emailConfig);
      case NotificationType.SMS:
        return new SmsNotification(data, this.smsGateway);
      case NotificationType.PUSH:
        return new PushNotification(data, this.pushService);
      default:
        throw new Error(`Unknown notification type: ${type}`);
    }
  }
}
```

```java
// BAD: Singleton pattern misuse
public class UserService {
    private static UserService instance;

    public static UserService getInstance() {
        if (instance == null) {
            instance = new UserService();  // Not thread-safe, hard to test
        }
        return instance;
    }
}

// GOOD: Dependency injection instead
@Service
public class UserService {
    private final UserRepository userRepository;

    @Autowired
    public UserService(UserRepository userRepository) {
        this.userRepository = userRepository;
    }
}
```

### 2.3 Missing Patterns

**Check for opportunities:**
- [ ] Complex conditionals -> Strategy pattern
- [ ] Complex object creation -> Builder pattern
- [ ] Cross-cutting concerns -> Decorator pattern
- [ ] Event handling -> Observer/Event pattern
- [ ] Data access -> Repository pattern

---

## 3. Module Coupling and Cohesion

### 3.1 Coupling Analysis

**Search:**
```
Grep: import|require|use|from
```

**Types of coupling (worst to best):**
1. **Content coupling** - Module directly modifies another's internals
2. **Common coupling** - Modules share global data
3. **Control coupling** - One module controls another's flow
4. **Stamp coupling** - Modules share composite data structure
5. **Data coupling** - Modules share only necessary data (GOOD)
6. **Message coupling** - Modules communicate via messages (BEST)

**Check for:**
- [ ] No circular dependencies between modules
- [ ] Modules communicate through well-defined interfaces
- [ ] No god objects that everything depends on
- [ ] Changes in one module don't cascade
- [ ] Modules can be tested independently

**Problematic patterns:**

```typescript
// BAD: Circular dependency
// file: moduleA.ts
import { functionB } from './moduleB';
export function functionA() { functionB(); }

// file: moduleB.ts
import { functionA } from './moduleA';  // Circular!
export function functionB() { functionA(); }

// BAD: God object everything depends on
// file: appContext.ts
export class AppContext {
  public database: Database;
  public cache: Cache;
  public logger: Logger;
  public config: Config;
  public userService: UserService;
  public orderService: OrderService;
  // ... 50 more properties
}
```

**Mermaid diagram for coupling visualization:**

```mermaid
graph LR
    subgraph "High Coupling (BAD)"
        A1[Module A] <--> B1[Module B]
        A1 <--> C1[Module C]
        B1 <--> C1
        B1 <--> D1[Module D]
        C1 <--> D1
    end

    subgraph "Low Coupling (GOOD)"
        A2[Module A] --> I[Interface]
        B2[Module B] --> I
        C2[Module C] --> I
        D2[Module D] --> I
    end
```

### 3.2 Cohesion Analysis

**Types of cohesion (worst to best):**
1. **Coincidental** - Random grouping
2. **Logical** - Similar operations grouped (e.g., all validators)
3. **Temporal** - Things done at same time grouped
4. **Procedural** - Steps in a process grouped
5. **Communicational** - Same data users grouped
6. **Sequential** - Output of one is input of next
7. **Functional** - Single, well-defined purpose (BEST)

**Check for:**
- [ ] Each module has single, clear purpose
- [ ] All elements of module work toward same goal
- [ ] No "util" classes that collect unrelated functions
- [ ] Module name accurately describes contents

**Problematic patterns:**

```typescript
// BAD: Low cohesion utility class
class Utils {
  static formatDate(date: Date): string { ... }
  static validateEmail(email: string): boolean { ... }
  static calculateTax(amount: number): number { ... }
  static encryptPassword(password: string): string { ... }
  static parseJsonSafely(json: string): object { ... }
}

// GOOD: High cohesion focused modules
class DateFormatter { ... }
class EmailValidator { ... }
class TaxCalculator { ... }
class PasswordHasher { ... }
class JsonParser { ... }
```

---

## 4. Scalability Concerns

### 4.1 Horizontal Scalability

**Search:**
```
Grep: session|state|static.*=|global|singleton
```

**Check for:**
- [ ] No in-memory session state (use Redis/external store)
- [ ] No file-based state (use object storage)
- [ ] Stateless services where possible
- [ ] Proper cache invalidation strategies
- [ ] No single points of failure

**Problematic patterns:**

```typescript
// BAD: In-memory state
class UserSessionManager {
  private sessions: Map<string, Session> = new Map();  // Lost on restart!

  getSession(token: string): Session {
    return this.sessions.get(token);
  }
}

// GOOD: External state store
class UserSessionManager {
  constructor(private readonly redis: Redis) {}

  async getSession(token: string): Promise<Session> {
    const data = await this.redis.get(`session:${token}`);
    return data ? JSON.parse(data) : null;
  }
}
```

### 4.2 Performance Bottlenecks

**Search:**
```
Grep: for.*await|Promise\.all|SELECT \*|N\+1|batch
```

**Check for:**
- [ ] No N+1 query problems
- [ ] Batch operations where appropriate
- [ ] Proper pagination for large datasets
- [ ] Async operations parallelized when independent
- [ ] Database queries optimized

**Problematic patterns:**

```typescript
// BAD: N+1 query problem
async function getOrdersWithCustomers(orders: Order[]) {
  for (const order of orders) {
    order.customer = await this.customerRepo.findById(order.customerId);  // N queries!
  }
}

// GOOD: Batch loading
async function getOrdersWithCustomers(orders: Order[]) {
  const customerIds = orders.map(o => o.customerId);
  const customers = await this.customerRepo.findByIds(customerIds);  // 1 query
  const customerMap = new Map(customers.map(c => [c.id, c]));
  orders.forEach(o => o.customer = customerMap.get(o.customerId));
}
```

```python
# BAD: Sequential when parallel is possible
async def fetch_all_data():
    users = await fetch_users()
    orders = await fetch_orders()  # Waits for users unnecessarily
    products = await fetch_products()  # Waits for orders unnecessarily
    return users, orders, products

# GOOD: Parallel fetching
async def fetch_all_data():
    users, orders, products = await asyncio.gather(
        fetch_users(),
        fetch_orders(),
        fetch_products()
    )
    return users, orders, products
```

### 4.3 Resource Management

**Check for:**
- [ ] Connection pools properly configured
- [ ] Resources closed after use
- [ ] Memory leaks prevented
- [ ] File handles released
- [ ] Background jobs don't accumulate

---

## 5. API Design

### 5.1 API Contract Consistency

**Search:**
```
Glob: **/*controller*.{ts,js,py,php,cs,java}
Glob: **/routes/**/*.{ts,js,go,rs}
Grep: @Get|@Post|@Put|@Patch|@Delete|app\.(get|post|put|patch|delete)
```

**Check for:**
- [ ] Consistent naming conventions (kebab-case URLs)
- [ ] RESTful resource design
- [ ] Proper HTTP methods used
- [ ] Consistent response format
- [ ] Proper status codes returned
- [ ] Versioning strategy in place

**Problematic patterns:**

```typescript
// BAD: Inconsistent API design
@Get('/getUsers')          // Should be GET /users
@Post('/users/delete')     // Should be DELETE /users/:id
@Get('/user_orders')       // Inconsistent casing
@Post('/createOrder')      // Should be POST /orders

// GOOD: RESTful design
@Get('/users')
@Get('/users/:id')
@Post('/users')
@Put('/users/:id')
@Delete('/users/:id')
@Get('/users/:id/orders')
```

### 5.2 Breaking Changes

**Check for:**
- [ ] API versioning for breaking changes
- [ ] Backward-compatible field additions
- [ ] Deprecation notices before removal
- [ ] No required field additions to existing endpoints

**Problematic patterns:**

```typescript
// BAD: Breaking change without versioning
// Before
interface UserResponse {
  name: string;  // Will be removed!
}

// After
interface UserResponse {
  firstName: string;  // Breaking: 'name' removed
  lastName: string;
}

// GOOD: Backward-compatible evolution
interface UserResponse {
  name: string;  // @deprecated - use firstName + lastName
  firstName: string;
  lastName: string;
}
```

---

## 6. State Management

### 6.1 State Location

**Search:**
```
Grep: useState|Redux|Vuex|MobX|state\s*=|store
```

**Check for:**
- [ ] State colocated with components that use it
- [ ] Global state only when necessary
- [ ] State normalized (no duplication)
- [ ] State updates immutable
- [ ] Derived state computed, not stored

**Problematic patterns:**

```typescript
// BAD: Duplicate state
interface AppState {
  users: User[];
  activeUser: User;  // Duplicate! Should be activeUserId
  userCount: number;  // Derived! Should be computed
}

// GOOD: Normalized state
interface AppState {
  users: Record<string, User>;
  activeUserId: string | null;
}

// Computed selectors
const getActiveUser = (state: AppState) =>
  state.activeUserId ? state.users[state.activeUserId] : null;
const getUserCount = (state: AppState) =>
  Object.keys(state.users).length;
```

### 6.2 Backend State

**Check for:**
- [ ] Transaction boundaries properly defined
- [ ] Optimistic locking for concurrent updates
- [ ] Event sourcing considered for audit requirements
- [ ] Cache invalidation strategy defined

---

## 7. Technical Debt

### 7.1 Technical Debt Identification

**Search:**
```
Grep: TODO|FIXME|HACK|XXX|TEMP|WORKAROUND|@deprecated
```

**Check for:**
- [ ] TODOs have ticket references
- [ ] Deprecated code has migration path
- [ ] Hacks documented with context
- [ ] Temporary code has expiration plan
- [ ] Workarounds tracked for resolution

### 7.2 Debt Classification

**Categorize found debt:**

| Type | Description | Priority |
|------|-------------|----------|
| Architectural | Layer violations, poor structure | High |
| Design | Missing patterns, poor abstractions | Medium |
| Code | Duplication, complexity | Medium |
| Testing | Missing tests, poor coverage | Medium |
| Documentation | Missing docs, outdated | Low |

---

## 8. Cross-Cutting Concerns

### 8.1 Logging

**Search:**
```
Grep: console\.(log|error|warn)|logger\.|log\.|print\(|fmt\.Print
```

**Check for:**
- [ ] Consistent logging framework used
- [ ] Appropriate log levels
- [ ] Structured logging (JSON)
- [ ] No sensitive data logged
- [ ] Correlation IDs for tracing

### 8.2 Error Handling

**Check for:**
- [ ] Consistent error hierarchy
- [ ] Errors translated at boundaries
- [ ] Domain errors vs technical errors separated
- [ ] Error recovery strategies defined

### 8.3 Configuration

**Search:**
```
Grep: process\.env|os\.environ|@Value|config\.|\.env
```

**Check for:**
- [ ] Configuration externalized
- [ ] Secrets not in code
- [ ] Environment-specific config supported
- [ ] Validation of required config at startup

---

## 9. Tech-Stack Specific Architecture

### 9.1 TypeScript/Node.js

**Common architectures:**
- NestJS Modules
- Express middleware layers
- Next.js app router

**Check for:**
- [ ] Proper module boundaries
- [ ] Middleware order correct
- [ ] Server/client code separated (Next.js)

### 9.2 Python

**Common architectures:**
- Django apps
- FastAPI routers
- Flask blueprints

**Check for:**
- [ ] App boundaries clear
- [ ] No circular imports
- [ ] Async/sync separation

### 9.3 Go

**Common architectures:**
- Clean Architecture
- Standard project layout

**Check for:**
- [ ] Internal vs cmd separation
- [ ] Interface-based dependencies
- [ ] Proper package visibility

### 9.4 Java/Spring

**Common architectures:**
- Layered architecture
- Hexagonal ports/adapters

**Check for:**
- [ ] @Service/@Repository separation
- [ ] Proper bean scoping
- [ ] Transaction boundaries

### 9.5 Rust

**Common architectures:**
- Workspace with crates
- Module hierarchy

**Check for:**
- [ ] Pub visibility minimal
- [ ] Error type per crate
- [ ] Trait-based abstraction

### 9.6 .NET/C#

**Common architectures:**
- Clean Architecture
- CQRS pattern

**Check for:**
- [ ] Project references direction
- [ ] Interface segregation
- [ ] Dependency injection setup

### 9.7 PHP/Laravel

**Common architectures:**
- MVC
- Domain-Driven Design

**Check for:**
- [ ] Service layer present
- [ ] Repository pattern
- [ ] No business logic in controllers

---

## 10. Architecture Diagrams

Provide Mermaid diagrams for:

### Current Architecture
```mermaid
graph TB
    subgraph "Current State"
        C[Controllers] --> S[Services]
        S --> R[Repositories]
        S --> E[External APIs]
        R --> DB[(Database)]
    end
```

### Recommended Architecture
```mermaid
graph TB
    subgraph "Presentation"
        API[API Controllers]
        GQL[GraphQL Resolvers]
    end

    subgraph "Application"
        UC[Use Cases]
        CMD[Commands]
        QRY[Queries]
    end

    subgraph "Domain"
        ENT[Entities]
        VO[Value Objects]
        DS[Domain Services]
        RP[Repository Ports]
    end

    subgraph "Infrastructure"
        ORM[ORM Adapters]
        EXT[External Adapters]
        MSG[Message Queue]
    end

    API --> UC
    GQL --> UC
    UC --> ENT
    UC --> RP
    ORM -.->|implements| RP
    EXT -.->|implements| RP
```

---

## 11. Severity Classification

### Critical
- Circular dependencies preventing deployment
- Missing transaction boundaries causing data corruption
- Security-impacting architecture flaws

### High
- Layer violations causing tight coupling
- Missing abstractions causing cascade changes
- Scalability blockers

### Medium
- Pattern misuse
- Moderate coupling issues
- Technical debt accumulation

### Low
- Minor cohesion issues
- Documentation gaps
- Style inconsistencies

### Info
- Optimization opportunities
- Pattern suggestions
- Best practice recommendations

---

## 12. Output Format

For each finding:

```
FINDING: [ARCH01] Descriptive Title
SEVERITY: Critical|High|Medium|Low|Info
CATEGORY: LayerViolation|DesignPattern|Coupling|Cohesion|Scalability|API|State|TechDebt|CrossCutting
FILE: path/to/file.ext:lineNumber
DESCRIPTION: What the architectural issue is
CODE:
```language
// Current implementation
```
SUGGESTION: Recommended architectural change
```language
// Suggested implementation
```
DIAGRAM:
```mermaid
// Visual representation if applicable
```
RATIONALE: Why this matters for the system's long-term health
```

---

## 13. Architecture Review Checklist

- [ ] Clean dependency direction (outside -> inside)
- [ ] No circular dependencies
- [ ] Appropriate pattern usage
- [ ] Low coupling between modules
- [ ] High cohesion within modules
- [ ] Scalability considerations addressed
- [ ] API contracts consistent
- [ ] State management appropriate
- [ ] Technical debt tracked
- [ ] Cross-cutting concerns handled consistently
