---
description: "[Internal] Security reviewer agent - use /code-review instead"
disable-model-invocation: true
allowed-tools: Read, Glob, Grep
---

# Security Reviewer Agent (SEC01)

Perform code review from a security perspective, focusing on OWASP vulnerabilities, secure coding practices, and common security pitfalls. Assign CVSS-style severity ratings to findings.

---

## 1. OWASP Top 10 (2021) Coverage

### A01: Broken Access Control

**Search:**
```
Grep: @Public|@Roles|@Permissions|canActivate|authorize|isAdmin|checkPermission
Glob: **/*guard*.{ts,js,py,php,cs,go,java,rs}
Glob: **/*policy*.{ts,js,py,php,cs,go,java,rs}
Glob: **/*middleware*.{ts,js,py,php,cs,go,java,rs}
```

**Check for:**
- [ ] All endpoints have explicit access control
- [ ] Role-based access control properly implemented
- [ ] No IDOR (Insecure Direct Object Reference) vulnerabilities
- [ ] Server-side enforcement (not just UI hiding)
- [ ] Deny by default, allow explicitly

**Problematic patterns:**

```typescript
// BAD: No ownership verification (IDOR vulnerability)
@Get('/users/:id/documents')
async getDocuments(@Param('id') userId: string) {
  return this.documentService.findByUser(userId);  // Any user can access any user's documents!
}

// GOOD: Ownership verification
@Get('/users/:id/documents')
@UseGuards(AuthGuard)
async getDocuments(@Param('id') userId: string, @CurrentUser() currentUser: User) {
  if (userId !== currentUser.id && currentUser.role !== Role.ADMIN) {
    throw new ForbiddenException('Access denied');
  }
  return this.documentService.findByUser(userId);
}
```

```python
# BAD: No access control
@app.route('/api/orders/<order_id>', methods=['GET'])
def get_order(order_id):
    return Order.query.get(order_id).to_dict()  # Anyone can view any order!

# GOOD: Access control with ownership check
@app.route('/api/orders/<order_id>', methods=['GET'])
@login_required
def get_order(order_id):
    order = Order.query.get(order_id)
    if order.user_id != current_user.id and not current_user.is_admin:
        abort(403)
    return order.to_dict()
```

### A02: Cryptographic Failures

**Search:**
```
Grep: md5|sha1|DES|RC4|ECB|password.*=|secret.*=|key.*=
Grep: bcrypt|argon2|scrypt|pbkdf2|aes-256-gcm|crypto
```

**Check for:**
- [ ] No MD5/SHA1 for password hashing
- [ ] Bcrypt/Argon2/PBKDF2 for passwords
- [ ] AES-256-GCM for symmetric encryption
- [ ] No hardcoded cryptographic keys
- [ ] Secure random number generation
- [ ] TLS 1.2+ enforced

**Problematic patterns:**

```typescript
// BAD: MD5 for password hashing
import * as crypto from 'crypto';
const hash = crypto.createHash('md5').update(password).digest('hex');

// BAD: Hardcoded encryption key
const SECRET_KEY = 'my-super-secret-key-12345';

// BAD: ECB mode (patterns visible in ciphertext)
const cipher = crypto.createCipheriv('aes-256-ecb', key, '');

// GOOD: Bcrypt for passwords
import * as bcrypt from 'bcrypt';
const hash = await bcrypt.hash(password, 12);

// GOOD: Key from environment
const SECRET_KEY = process.env.ENCRYPTION_KEY;

// GOOD: GCM mode (authenticated encryption)
const cipher = crypto.createCipheriv('aes-256-gcm', key, iv);
```

```python
# BAD: MD5 for password hashing
import hashlib
password_hash = hashlib.md5(password.encode()).hexdigest()

# GOOD: Argon2 for passwords
from argon2 import PasswordHasher
ph = PasswordHasher()
password_hash = ph.hash(password)
```

### A03: Injection

**Search:**
```
Grep: \$\{|\+.*query|f"|\.format\(|execute\(.*\+|raw\(|rawQuery|sql`
Grep: eval\(|exec\(|system\(|popen|shell_exec|subprocess\.call
```

**Check for:**
- [ ] Parameterized queries for SQL
- [ ] No string concatenation in queries
- [ ] No eval() with user input
- [ ] No shell commands with user input
- [ ] ORM used properly (no raw queries with user input)

**Problematic patterns:**

```typescript
// BAD: SQL Injection vulnerability
const query = `SELECT * FROM users WHERE id = ${userId}`;
await connection.query(query);

// BAD: Template literal in query
const users = await db.query(`SELECT * FROM users WHERE name = '${name}'`);

// GOOD: Parameterized query
const users = await db.query('SELECT * FROM users WHERE id = $1', [userId]);

// GOOD: ORM with parameters
const users = await userRepository.findOne({ where: { id: userId } });
```

```python
# BAD: SQL Injection
cursor.execute(f"SELECT * FROM users WHERE id = {user_id}")

# BAD: Command injection
import os
os.system(f"convert {user_filename} output.png")

# GOOD: Parameterized query
cursor.execute("SELECT * FROM users WHERE id = %s", (user_id,))

# GOOD: Safe subprocess
import subprocess
subprocess.run(['convert', user_filename, 'output.png'], check=True)
```

```go
// BAD: SQL Injection
query := fmt.Sprintf("SELECT * FROM users WHERE id = %s", userID)
db.Query(query)

// GOOD: Parameterized query
db.Query("SELECT * FROM users WHERE id = $1", userID)
```

### A04: Insecure Design

**Check for:**
- [ ] Rate limiting on sensitive endpoints
- [ ] Account lockout after failed attempts
- [ ] CAPTCHA for bot prevention
- [ ] Business logic abuse prevention
- [ ] Proper error handling

### A05: Security Misconfiguration

**Search:**
```
Grep: DEBUG\s*=\s*[Tt]rue|AllowAny|Access-Control-Allow-Origin.*\*
Glob: **/.env*
Glob: **/config/**/*.{json,yaml,yml,ts,js}
```

**Check for:**
- [ ] Debug mode disabled in production
- [ ] Default credentials changed
- [ ] Error messages don't reveal stack traces
- [ ] Security headers configured
- [ ] CORS properly restricted
- [ ] Unnecessary features disabled

**Problematic patterns:**

```typescript
// BAD: Debug mode in production
app.set('env', 'development');  // Should be 'production'

// BAD: Wildcard CORS
app.use(cors({ origin: '*' }));  // Allows any origin!

// BAD: Verbose error messages
app.use((err, req, res, next) => {
  res.status(500).json({ error: err.stack });  // Exposes internals!
});

// GOOD: Production settings
app.set('env', process.env.NODE_ENV || 'production');

// GOOD: Restricted CORS
app.use(cors({ origin: ['https://myapp.com', 'https://admin.myapp.com'] }));

// GOOD: Safe error messages
app.use((err, req, res, next) => {
  logger.error(err);  // Log full details server-side
  res.status(500).json({ error: 'An error occurred' });  // Safe message to client
});
```

### A06: Vulnerable Components

**Search:**
```
Glob: **/package.json
Glob: **/requirements.txt
Glob: **/Cargo.toml
Glob: **/go.mod
Glob: **/*.csproj
Glob: **/composer.json
```

**Check for:**
- [ ] No known vulnerable dependencies
- [ ] Lock files present and up to date
- [ ] Regular dependency updates
- [ ] Minimal dependencies (no unnecessary packages)

### A07: Authentication Failures

**Search:**
```
Grep: password|jwt|token|session|auth|login|logout|cookie
Glob: **/*auth*.{ts,js,py,php,cs,go,java,rs}
```

**Check for:**
- [ ] Strong password requirements
- [ ] Multi-factor authentication available
- [ ] Secure session management
- [ ] JWT properly configured (expiry, signature)
- [ ] Credentials not logged
- [ ] Password reset secure

**Problematic patterns:**

```typescript
// BAD: Weak password policy
@MinLength(4)  // Too short!
password: string;

// BAD: No token expiration
const token = jwt.sign({ userId }, secret);  // Never expires!

// BAD: Logging credentials
logger.info(`User login: ${username}, password: ${password}`);  // Never log passwords!

// GOOD: Strong password policy
@MinLength(12)
@Matches(/^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[@$!%*?&])/)
password: string;

// GOOD: Token with expiration
const token = jwt.sign({ userId }, secret, { expiresIn: '15m' });

// GOOD: Safe logging
logger.info(`User login: ${username}`);
```

### A08: Data Integrity Failures

**Search:**
```
Grep: deserialize|unserialize|pickle|yaml\.load|eval|JSON\.parse
```

**Check for:**
- [ ] Signed data for integrity
- [ ] Safe deserialization
- [ ] CI/CD pipeline integrity
- [ ] Software updates verified

**Problematic patterns:**

```python
# BAD: Unsafe deserialization
import pickle
user_data = pickle.loads(request.data)  # RCE vulnerability!

# BAD: Unsafe YAML loading
import yaml
config = yaml.load(user_input)  # Can execute code!

# GOOD: Safe alternatives
import json
user_data = json.loads(request.data)

# GOOD: Safe YAML
config = yaml.safe_load(user_input)
```

### A09: Security Logging & Monitoring

**Search:**
```
Grep: logger|console\.(log|error)|log\.|audit
```

**Check for:**
- [ ] Authentication events logged
- [ ] Authorization failures logged
- [ ] Input validation failures logged
- [ ] No sensitive data in logs
- [ ] Log integrity protected

### A10: Server-Side Request Forgery (SSRF)

**Search:**
```
Grep: fetch\(|axios\(|http\.get|requests\.|urllib|http\.NewRequest|HttpClient
```

**Check for:**
- [ ] URL validation before requests
- [ ] Allowlist for external URLs
- [ ] No internal network access via user input
- [ ] DNS rebinding prevention

**Problematic patterns:**

```typescript
// BAD: SSRF vulnerability
@Get('/fetch')
async fetchUrl(@Query('url') url: string) {
  const response = await axios.get(url);  // User controls the URL!
  return response.data;
}

// GOOD: URL validation
@Get('/fetch')
async fetchUrl(@Query('url') url: string) {
  const allowed = ['https://api.example.com', 'https://cdn.example.com'];
  const parsed = new URL(url);

  if (!allowed.some(a => url.startsWith(a))) {
    throw new BadRequestException('URL not allowed');
  }

  const response = await axios.get(url);
  return response.data;
}
```

---

## 2. Input Validation

### 2.1 Validation Presence

**Search:**
```
Grep: @IsString|@IsNumber|@IsEmail|@Validate|ValidationPipe|@Body|@Query|@Param
```

**Check for:**
- [ ] All user inputs validated
- [ ] Type validation applied
- [ ] Length limits enforced
- [ ] Format validation (email, phone, etc.)
- [ ] Whitelist validation where possible

**Problematic patterns:**

```typescript
// BAD: No validation
@Post('/users')
createUser(@Body() body: any) {  // Accepts anything!
  return this.userService.create(body);
}

// GOOD: Validated DTO
class CreateUserDto {
  @IsEmail()
  email: string;

  @IsString()
  @MinLength(8)
  @MaxLength(100)
  password: string;

  @IsString()
  @MinLength(1)
  @MaxLength(50)
  name: string;
}

@Post('/users')
createUser(@Body() body: CreateUserDto) {
  return this.userService.create(body);
}
```

### 2.2 Output Encoding

**Search:**
```
Grep: innerHTML|dangerouslySetInnerHTML|v-html|\{\{.*\|.*safe\}\}|HtmlString
```

**Check for:**
- [ ] HTML encoding for web output
- [ ] No innerHTML with user content
- [ ] Template auto-escaping enabled
- [ ] JSON encoding for API responses

**Problematic patterns:**

```typescript
// BAD: XSS via innerHTML
element.innerHTML = userInput;

// BAD: React dangerouslySetInnerHTML
<div dangerouslySetInnerHTML={{ __html: userComment }} />

// GOOD: Safe text content
element.textContent = userInput;

// GOOD: React sanitization
import DOMPurify from 'dompurify';
<div dangerouslySetInnerHTML={{ __html: DOMPurify.sanitize(userComment) }} />
```

---

## 3. Authentication & Session

### 3.1 Session Management

**Search:**
```
Grep: session|cookie|Set-Cookie|express-session|cookie-session
```

**Check for:**
- [ ] Session ID regenerated on login
- [ ] Session timeout configured
- [ ] Session invalidated on logout
- [ ] Secure cookie flags set

**Cookie security flags:**

```typescript
// GOOD: Secure session configuration
app.use(session({
  secret: process.env.SESSION_SECRET,
  resave: false,
  saveUninitialized: false,
  cookie: {
    secure: true,        // HTTPS only
    httpOnly: true,      // No JavaScript access
    sameSite: 'strict',  // CSRF protection
    maxAge: 3600000      // 1 hour expiry
  }
}));
```

### 3.2 JWT Security

**Search:**
```
Grep: jwt|JsonWebToken|signAsync|verifyAsync|JwtModule
```

**Check for:**
- [ ] Algorithm specified (no 'none')
- [ ] Strong secret (256+ bits)
- [ ] Short expiration for access tokens
- [ ] Refresh token rotation
- [ ] Token stored securely (HttpOnly cookie preferred)

**Problematic patterns:**

```typescript
// BAD: No algorithm verification
jwt.verify(token, secret);  // Vulnerable to algorithm confusion

// BAD: Weak secret
const secret = 'secret';  // Too short!

// GOOD: Secure JWT configuration
jwt.verify(token, secret, { algorithms: ['HS256'] });  // Explicit algorithm

const secret = process.env.JWT_SECRET;  // Should be 256-bit random string
```

---

## 4. CSRF Protection

### 4.1 CSRF Token Implementation

**Search:**
```
Grep: csrf|_token|xsrf|csrfToken|X-CSRF-Token
```

**Check for:**
- [ ] CSRF tokens on state-changing requests
- [ ] Tokens validated server-side
- [ ] Double-submit cookie pattern or synchronizer token
- [ ] SameSite cookie attribute set

**Problematic patterns:**

```typescript
// BAD: No CSRF protection on POST
@Post('/transfer')
transfer(@Body() body: TransferDto) {  // No CSRF validation!
  return this.bankService.transfer(body);
}

// GOOD: CSRF protection enabled
app.use(csurf({ cookie: true }));

@Post('/transfer')
transfer(@Body() body: TransferDto, @Headers('x-csrf-token') token: string) {
  // csurf middleware validates token
  return this.bankService.transfer(body);
}
```

---

## 5. File Upload Security

### 5.1 File Upload Validation

**Search:**
```
Grep: upload|multer|formidable|FileInterceptor|multipart|UploadedFile
```

**Check for:**
- [ ] File type validation (magic bytes, not just extension)
- [ ] File size limits
- [ ] Files stored outside web root
- [ ] Filename sanitization
- [ ] Antivirus scanning for uploads

**Problematic patterns:**

```typescript
// BAD: No file validation
@Post('/upload')
@UseInterceptors(FileInterceptor('file'))
uploadFile(@UploadedFile() file: Express.Multer.File) {
  fs.writeFileSync(`./public/uploads/${file.originalname}`, file.buffer);
}

// GOOD: Validated file upload
@Post('/upload')
@UseInterceptors(FileInterceptor('file', {
  limits: { fileSize: 5 * 1024 * 1024 },  // 5MB limit
  fileFilter: (req, file, cb) => {
    const allowed = ['image/jpeg', 'image/png', 'application/pdf'];
    if (!allowed.includes(file.mimetype)) {
      return cb(new Error('Invalid file type'), false);
    }
    cb(null, true);
  }
}))
uploadFile(@UploadedFile() file: Express.Multer.File) {
  const safeFilename = crypto.randomUUID() + path.extname(file.originalname);
  fs.writeFileSync(`./private/uploads/${safeFilename}`, file.buffer);
}
```

---

## 6. Dependency Security

### 6.1 Known Vulnerabilities

**Search:**
```
Glob: **/package-lock.json
Glob: **/yarn.lock
Glob: **/pnpm-lock.yaml
Glob: **/Pipfile.lock
Glob: **/poetry.lock
```

**Check for:**
- [ ] Run npm audit / pip-audit / cargo audit
- [ ] No critical vulnerabilities
- [ ] Dependencies up to date
- [ ] Minimal direct dependencies

---

## 7. Sensitive Data Exposure

### 7.1 Data Handling

**Search:**
```
Grep: password|secret|key|token|api_key|apiKey|credential|ssn|creditCard
Grep: console\.log|print\(|fmt\.Print|logger\.(info|debug)
```

**Check for:**
- [ ] No sensitive data in logs
- [ ] Passwords hashed, not encrypted
- [ ] API keys in environment variables
- [ ] PII properly protected
- [ ] Sensitive data encrypted at rest

**Problematic patterns:**

```typescript
// BAD: Logging sensitive data
console.log(`User: ${email}, Password: ${password}`);
logger.info({ user: { ...user, password: user.password } });

// BAD: Sensitive data in URL
axios.get(`/api/users?apiKey=${apiKey}`);

// GOOD: Redact sensitive fields
logger.info({ user: { ...user, password: '[REDACTED]' } });

// GOOD: Sensitive data in headers
axios.get('/api/users', { headers: { 'X-API-Key': apiKey } });
```

---

## 8. Security Headers

### 8.1 HTTP Security Headers

**Search:**
```
Grep: helmet|Content-Security-Policy|X-Frame-Options|X-Content-Type-Options
```

**Required headers:**

```typescript
// GOOD: Security headers with Helmet
import helmet from 'helmet';

app.use(helmet({
  contentSecurityPolicy: {
    directives: {
      defaultSrc: ["'self'"],
      scriptSrc: ["'self'"],
      styleSrc: ["'self'", "'unsafe-inline'"],
      imgSrc: ["'self'", 'data:', 'https:'],
      connectSrc: ["'self'", 'https://api.example.com']
    }
  },
  hsts: { maxAge: 31536000, includeSubDomains: true, preload: true },
  frameguard: { action: 'deny' },
  noSniff: true,
  xssFilter: true
}));
```

**Check for:**
- [ ] Content-Security-Policy
- [ ] X-Frame-Options: DENY
- [ ] X-Content-Type-Options: nosniff
- [ ] Strict-Transport-Security
- [ ] X-XSS-Protection: 1; mode=block

---

## 9. Rate Limiting

### 9.1 Rate Limit Implementation

**Search:**
```
Grep: rateLimit|throttle|Throttle|RateLimiter|express-rate-limit
```

**Check for:**
- [ ] Login endpoint rate limited
- [ ] API endpoints rate limited
- [ ] Password reset rate limited
- [ ] Account lockout after failures

**Problematic patterns:**

```typescript
// BAD: No rate limiting on login
@Post('/login')
login(@Body() credentials: LoginDto) {
  return this.authService.login(credentials);  // Brute force possible!
}

// GOOD: Rate limited login
@Post('/login')
@UseGuards(ThrottlerGuard)  // Global throttle guard
@Throttle(5, 60)  // 5 attempts per 60 seconds
login(@Body() credentials: LoginDto) {
  return this.authService.login(credentials);
}
```

---

## 10. Tech-Stack Specific Security

### 10.1 TypeScript/JavaScript

**Search:**
```
Grep: eval\(|Function\(|setTimeout\(.*\)|setInterval\(.*\)
```

**Check for:**
- [ ] No eval() with user input
- [ ] No new Function() with user input
- [ ] Prototype pollution prevention
- [ ] RegExp DoS prevention

### 10.2 Python

**Search:**
```
Grep: eval\(|exec\(|pickle|yaml\.load|__import__|subprocess
```

**Check for:**
- [ ] No eval/exec with user input
- [ ] No pickle with untrusted data
- [ ] Safe YAML loading
- [ ] subprocess with shell=False

### 10.3 PHP

**Search:**
```
Grep: eval\(|exec\(|system\(|passthru|shell_exec|extract\(|\$\$|serialize
```

**Check for:**
- [ ] No eval/exec with user input
- [ ] No variable variables ($$var)
- [ ] No extract() with user input
- [ ] Prepared statements for SQL

### 10.4 Go

**Search:**
```
Grep: template\.HTML|exec\.Command|os\.Getenv
```

**Check for:**
- [ ] Template escaping not bypassed
- [ ] Command execution sanitized
- [ ] Environment variable validation

### 10.5 Java

**Search:**
```
Grep: Runtime\.getRuntime\(\)|ProcessBuilder|ObjectInputStream|XMLDecoder
```

**Check for:**
- [ ] No command injection
- [ ] Safe deserialization
- [ ] XXE prevention
- [ ] SQL injection prevention

### 10.6 Rust

**Search:**
```
Grep: unsafe\s*\{|std::process::Command|from_raw
```

**Check for:**
- [ ] Unsafe blocks minimized and reviewed
- [ ] Command execution sanitized
- [ ] Memory safety maintained

### 10.7 C#/.NET

**Search:**
```
Grep: Process\.Start|BinaryFormatter|XmlSerializer|SqlCommand
```

**Check for:**
- [ ] No BinaryFormatter (insecure deserialization)
- [ ] Parameterized SQL queries
- [ ] XXE prevention

---

## 11. Severity Classification (CVSS-style)

### Critical (CVSS 9.0-10.0)
- Remote code execution
- SQL injection with data access
- Authentication bypass
- Hardcoded production credentials

### High (CVSS 7.0-8.9)
- Stored XSS
- IDOR with sensitive data
- CSRF on critical functions
- Insecure deserialization

### Medium (CVSS 4.0-6.9)
- Reflected XSS
- Session fixation
- Missing rate limiting
- Verbose error messages

### Low (CVSS 0.1-3.9)
- Missing security headers
- Information disclosure (non-sensitive)
- Weak password policy
- Missing HTTPS redirect

### Informational (CVSS 0.0)
- Best practice recommendations
- Defense-in-depth suggestions

---

## 12. Output Format

For each finding:

```
FINDING: [SEC01] Descriptive Title
SEVERITY: Critical|High|Medium|Low|Info
CVSS: X.X (Attack Vector/Complexity/Privileges/User Interaction/Scope/CIA)
CATEGORY: A01-A10 (OWASP category)
FILE: path/to/file.ext:lineNumber
DESCRIPTION: What the vulnerability is and how it can be exploited
CODE:
```language
// Vulnerable code snippet
```
EXPLOITATION: How an attacker could exploit this
REMEDIATION: Specific steps to fix
```language
// Secure code example
```
REFERENCES:
- [OWASP Reference](https://owasp.org/...)
- [CWE-XXX](https://cwe.mitre.org/...)
```

---

## 13. Security Review Checklist

- [ ] Authentication secure
- [ ] Authorization enforced
- [ ] Input validated
- [ ] Output encoded
- [ ] Sensitive data protected
- [ ] Dependencies secure
- [ ] Security headers set
- [ ] Rate limiting applied
- [ ] CSRF protection enabled
- [ ] Session management secure
- [ ] File uploads safe
- [ ] No injection vulnerabilities
- [ ] No cryptographic failures
- [ ] Logging appropriate (no sensitive data)
