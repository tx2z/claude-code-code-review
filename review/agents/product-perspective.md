---
description: "[Internal] Product perspective review agent - use /code-review instead"
disable-model-invocation: true
allowed-tools: Read, Glob, Grep
---

# Product Perspective Review Agent (PROD01)

Perform code review from a product manager/UX perspective, focusing on user experience implications, feature completeness, accessibility, internationalization, and product quality. Evaluate how code changes impact the end user.

---

## 1. Feature Completeness

### 1.1 Requirements Coverage

**Search:**
```
Grep: TODO|FIXME|NotImplemented|throw.*Error\('Not implemented|pass\s*#|unimplemented!
```

**Check for:**
- [ ] All acceptance criteria met
- [ ] No placeholder implementations
- [ ] Edge cases handled
- [ ] Error states implemented
- [ ] Success states implemented
- [ ] Empty states handled

**Problematic patterns:**

```typescript
// BAD: Placeholder implementation
async function processPayment(order: Order): Promise<PaymentResult> {
  // TODO: Implement payment processing
  throw new Error('Not implemented');
}

// BAD: Missing edge cases
function displayProducts(products: Product[]) {
  return products.map(p => <ProductCard product={p} />);
  // Missing: What if products is empty?
}

// GOOD: Complete implementation with states
function displayProducts(products: Product[]) {
  if (products.length === 0) {
    return <EmptyState
      icon={<ShoppingBagIcon />}
      title="No products found"
      description="Try adjusting your filters or check back later"
      action={{ label: "Clear filters", onClick: clearFilters }}
    />;
  }
  return products.map(p => <ProductCard key={p.id} product={p} />);
}
```

```python
# BAD: Pass placeholder
def calculate_shipping(order):
    pass  # Implement later

# GOOD: Complete with error handling
def calculate_shipping(order):
    if not order.items:
        raise ValueError("Cannot calculate shipping for empty order")
    if not order.shipping_address:
        raise ValueError("Shipping address required")

    weight = sum(item.weight * item.quantity for item in order.items)
    return shipping_calculator.calculate(
        weight=weight,
        destination=order.shipping_address,
        method=order.shipping_method
    )
```

### 1.2 Happy Path vs Edge Cases

**Check for:**
- [ ] Zero items/empty lists handled
- [ ] First-time user experience
- [ ] Maximum limits handled
- [ ] Invalid input gracefully handled
- [ ] Network errors handled
- [ ] Timeout scenarios covered

**Problematic patterns:**

```typescript
// BAD: Only happy path
function UserDashboard({ user }: { user: User }) {
  return (
    <div>
      <h1>Welcome, {user.name}!</h1>
      <RecentOrders orders={user.orders} />  // What if no orders?
      <RecommendedProducts products={user.recommendations} />  // What if no recommendations?
    </div>
  );
}

// GOOD: All states handled
function UserDashboard({ user }: { user: User }) {
  return (
    <div>
      <h1>Welcome, {user.name}!</h1>

      <section aria-label="Recent Orders">
        {user.orders.length > 0 ? (
          <RecentOrders orders={user.orders} />
        ) : (
          <EmptyState
            title="No orders yet"
            description="Start shopping to see your orders here"
            action={{ label: "Browse products", href: "/products" }}
          />
        )}
      </section>

      <section aria-label="Recommended for you">
        {user.recommendations.length > 0 ? (
          <RecommendedProducts products={user.recommendations} />
        ) : (
          <LoadingPlaceholder count={4} />  // Show skeleton while generating
        )}
      </section>
    </div>
  );
}
```

---

## 2. User Experience (UX)

### 2.1 Loading States

**Search:**
```
Grep: loading|isLoading|pending|Spinner|Skeleton|Loader|suspense
```

**Check for:**
- [ ] Loading indicators for async operations
- [ ] Skeleton loaders for content
- [ ] Progress indicators for long operations
- [ ] Button loading states during submit
- [ ] Optimistic updates where appropriate

**Problematic patterns:**

```typescript
// BAD: No loading state
function ProductList() {
  const [products, setProducts] = useState([]);

  useEffect(() => {
    fetchProducts().then(setProducts);
  }, []);

  return <ProductGrid products={products} />;  // Blank screen while loading!
}

// GOOD: Proper loading states
function ProductList() {
  const { data: products, isLoading, error } = useQuery('products', fetchProducts);

  if (isLoading) {
    return <ProductGridSkeleton count={12} />;
  }

  if (error) {
    return <ErrorState message="Failed to load products" retry={refetch} />;
  }

  return <ProductGrid products={products} />;
}
```

```typescript
// BAD: Button doesn't show loading
<button onClick={handleSubmit}>Submit Order</button>

// GOOD: Button with loading state
<button
  onClick={handleSubmit}
  disabled={isSubmitting}
  aria-busy={isSubmitting}
>
  {isSubmitting ? (
    <>
      <Spinner size="sm" aria-hidden="true" />
      Processing...
    </>
  ) : (
    'Submit Order'
  )}
</button>
```

### 2.2 Error States

**Search:**
```
Grep: catch|error|Error|exception|fail|ErrorBoundary|onError
```

**Check for:**
- [ ] User-friendly error messages
- [ ] Actionable error states (retry, contact support)
- [ ] Error boundaries for component failures
- [ ] Form validation errors inline
- [ ] Network error handling

**Problematic patterns:**

```typescript
// BAD: Technical error message
catch (error) {
  alert(error.message);  // "SQLITE_CONSTRAINT: UNIQUE constraint failed"
}

// BAD: Generic unhelpful message
catch (error) {
  alert('An error occurred');  // What should user do?
}

// GOOD: User-friendly, actionable error
catch (error) {
  if (error.code === 'DUPLICATE_EMAIL') {
    showError({
      title: 'Email already registered',
      message: 'This email is already in use. Would you like to sign in instead?',
      actions: [
        { label: 'Sign in', onClick: () => navigate('/login') },
        { label: 'Use different email', onClick: () => emailInput.focus() }
      ]
    });
  } else if (error.code === 'NETWORK_ERROR') {
    showError({
      title: 'Connection problem',
      message: 'Please check your internet connection and try again.',
      actions: [{ label: 'Retry', onClick: handleSubmit }]
    });
  } else {
    showError({
      title: 'Something went wrong',
      message: 'Please try again or contact support if the problem persists.',
      actions: [
        { label: 'Retry', onClick: handleSubmit },
        { label: 'Contact support', href: '/support' }
      ]
    });
  }
}
```

### 2.3 Success States

**Check for:**
- [ ] Confirmation messages for actions
- [ ] Success animations/feedback
- [ ] Next step guidance
- [ ] Undo options where appropriate

**Problematic patterns:**

```typescript
// BAD: No feedback after action
async function handleDelete() {
  await deleteItem(itemId);
  fetchItems();  // Silent update
}

// GOOD: Clear feedback
async function handleDelete() {
  await deleteItem(itemId);
  showToast({
    type: 'success',
    message: 'Item deleted',
    action: {
      label: 'Undo',
      onClick: async () => {
        await restoreItem(itemId);
        fetchItems();
      }
    }
  });
  fetchItems();
}
```

### 2.4 Form Experience

**Search:**
```
Grep: <form|<Form|useForm|formik|react-hook-form|@submit|onSubmit
```

**Check for:**
- [ ] Inline validation as user types
- [ ] Clear error messages near relevant fields
- [ ] Sensible autofocus
- [ ] Proper input types (email, tel, number)
- [ ] Submit button states (disabled while submitting)
- [ ] Keyboard navigation works
- [ ] Form remembers state on navigation

**Problematic patterns:**

```typescript
// BAD: All errors at once after submit
function SignupForm() {
  const [errors, setErrors] = useState([]);

  const handleSubmit = (e) => {
    const newErrors = validateAll(formData);
    if (newErrors.length) {
      setErrors(newErrors);  // User sees all errors at once!
      return;
    }
  };
}

// GOOD: Progressive validation
function SignupForm() {
  const { register, formState: { errors } } = useForm({
    mode: 'onBlur'  // Validate on blur
  });

  return (
    <form>
      <div>
        <label htmlFor="email">Email</label>
        <input
          id="email"
          type="email"
          aria-invalid={!!errors.email}
          aria-describedby={errors.email ? 'email-error' : undefined}
          {...register('email', {
            required: 'Email is required',
            pattern: {
              value: /^[A-Z0-9._%+-]+@[A-Z0-9.-]+\.[A-Z]{2,}$/i,
              message: 'Please enter a valid email address'
            }
          })}
        />
        {errors.email && (
          <span id="email-error" role="alert">{errors.email.message}</span>
        )}
      </div>
    </form>
  );
}
```

---

## 3. Accessibility (a11y)

### 3.1 Semantic HTML

**Search:**
```
Grep: <div.*onClick|<span.*onClick|role=|aria-|<button|<nav|<main|<article|<section|<header|<footer
```

**Check for:**
- [ ] Interactive elements are buttons/links, not divs
- [ ] Proper heading hierarchy (h1 -> h2 -> h3)
- [ ] Semantic HTML elements used (nav, main, article, section)
- [ ] Form labels properly associated
- [ ] Tables have proper headers

**Problematic patterns:**

```typescript
// BAD: Div used as button
<div onClick={handleClick} className="button">
  Click me
</div>

// BAD: Missing label association
<label>Email</label>
<input type="email" />

// BAD: No heading hierarchy
<div className="title">Page Title</div>
<div className="section-title">Section</div>

// GOOD: Semantic HTML
<button type="button" onClick={handleClick}>
  Click me
</button>

// GOOD: Proper label association
<label htmlFor="email">Email</label>
<input id="email" type="email" />

// GOOD: Heading hierarchy
<h1>Page Title</h1>
<section>
  <h2>Section Title</h2>
  <p>Content...</p>
</section>
```

### 3.2 ARIA Attributes

**Search:**
```
Grep: aria-|role=|tabIndex|focus
```

**Check for:**
- [ ] aria-label for icon-only buttons
- [ ] aria-live for dynamic content
- [ ] aria-expanded for expandable sections
- [ ] aria-hidden for decorative elements
- [ ] role attributes only when needed

**Problematic patterns:**

```typescript
// BAD: Icon button without accessible name
<button onClick={handleClose}>
  <XIcon />
</button>

// BAD: Dynamic content not announced
<div>{errorMessage}</div>

// GOOD: Accessible icon button
<button
  onClick={handleClose}
  aria-label="Close dialog"
>
  <XIcon aria-hidden="true" />
</button>

// GOOD: Dynamic content announced
<div role="alert" aria-live="polite">
  {errorMessage}
</div>
```

### 3.3 Keyboard Navigation

**Search:**
```
Grep: onKeyDown|onKeyPress|onKeyUp|tabIndex|focus\(|useRef
```

**Check for:**
- [ ] All interactive elements focusable
- [ ] Focus visible indicators
- [ ] Tab order logical
- [ ] Escape key closes modals
- [ ] Arrow keys for menu navigation
- [ ] No keyboard traps

**Problematic patterns:**

```typescript
// BAD: Custom component not keyboard accessible
function Dropdown({ options }) {
  const [open, setOpen] = useState(false);

  return (
    <div onClick={() => setOpen(!open)}>  // No keyboard access!
      Select option
      {open && options.map(o => <div onClick={() => select(o)}>{o}</div>)}
    </div>
  );
}

// GOOD: Full keyboard accessibility
function Dropdown({ options }) {
  const [open, setOpen] = useState(false);
  const [activeIndex, setActiveIndex] = useState(-1);

  const handleKeyDown = (e) => {
    switch (e.key) {
      case 'Enter':
      case ' ':
        if (open && activeIndex >= 0) {
          select(options[activeIndex]);
        } else {
          setOpen(!open);
        }
        break;
      case 'ArrowDown':
        e.preventDefault();
        if (!open) setOpen(true);
        setActiveIndex(Math.min(activeIndex + 1, options.length - 1));
        break;
      case 'ArrowUp':
        e.preventDefault();
        setActiveIndex(Math.max(activeIndex - 1, 0));
        break;
      case 'Escape':
        setOpen(false);
        break;
    }
  };

  return (
    <div role="listbox" aria-expanded={open} onKeyDown={handleKeyDown}>
      <button
        type="button"
        aria-haspopup="listbox"
        onClick={() => setOpen(!open)}
      >
        Select option
      </button>
      {open && (
        <ul role="listbox">
          {options.map((o, i) => (
            <li
              key={o}
              role="option"
              aria-selected={activeIndex === i}
              onClick={() => select(o)}
            >
              {o}
            </li>
          ))}
        </ul>
      )}
    </div>
  );
}
```

### 3.4 Color and Contrast

**Check for:**
- [ ] Text contrast ratio >= 4.5:1 (normal) or 3:1 (large)
- [ ] Not relying solely on color to convey info
- [ ] Focus indicators visible
- [ ] Error states not just red color

**Problematic patterns:**

```css
/* BAD: Low contrast */
.text {
  color: #999;  /* Too light on white background */
  background: #fff;
}

/* BAD: Error only indicated by color */
.error-field {
  border-color: red;  /* What about colorblind users? */
}

/* GOOD: Sufficient contrast */
.text {
  color: #595959;  /* 7:1 ratio on white */
  background: #fff;
}

/* GOOD: Multiple indicators */
.error-field {
  border-color: #d32f2f;
  border-width: 2px;  /* Visual weight */
}
.error-field::before {
  content: '!';  /* Icon indicator */
  color: #d32f2f;
}
```

### 3.5 Screen Reader Testing

**Check for:**
- [ ] Images have alt text
- [ ] Decorative images hidden
- [ ] Link/button text meaningful
- [ ] Form instructions announced
- [ ] Tables have proper structure

---

## 4. Internationalization (i18n)

### 4.1 Text Externalization

**Search:**
```
Grep: t\(|i18n|intl|formatMessage|translate|\$t\(|__\(|gettext
Grep: ".*[A-Z].*"|'.*[A-Z].*'
```

**Check for:**
- [ ] All user-visible strings externalized
- [ ] No hardcoded text in code
- [ ] Pluralization handled
- [ ] Date/time/number formatting localized
- [ ] RTL layout support

**Problematic patterns:**

```typescript
// BAD: Hardcoded strings
<button>Submit</button>
<p>You have 5 items in your cart</p>
<span>Created on 12/25/2024</span>

// GOOD: Externalized strings
<button>{t('common.submit')}</button>
<p>{t('cart.itemCount', { count: items.length })}</p>
<span>
  {t('common.createdOn', {
    date: formatDate(createdAt, { locale })
  })}
</span>
```

```python
# BAD: Hardcoded strings
def get_greeting(user):
    return f"Hello, {user.name}!"

# GOOD: Translatable strings
from django.utils.translation import gettext as _

def get_greeting(user):
    return _("Hello, %(name)s!") % {'name': user.name}
```

### 4.2 Pluralization

**Check for:**
- [ ] Plural forms handled (1 item vs 2 items)
- [ ] Language-specific plural rules considered
- [ ] Zero case handled separately

**Problematic patterns:**

```typescript
// BAD: Simple ternary for plurals
<p>You have {count} item{count !== 1 ? 's' : ''}</p>

// GOOD: Proper pluralization
<p>
  {t('cart.itemCount', {
    count,
    // For languages with complex plural rules (Russian, Arabic, etc.)
  })}
</p>
```

### 4.3 Cultural Considerations

**Check for:**
- [ ] Date formats localized
- [ ] Number formats (1,000.00 vs 1.000,00)
- [ ] Currency formatting
- [ ] Time zones handled
- [ ] Name order flexibility (given/family name)

---

## 5. Analytics & Tracking

### 5.1 Event Tracking

**Search:**
```
Grep: analytics|track|gtag|ga\(|mixpanel|amplitude|segment|dataLayer
```

**Check for:**
- [ ] Key user actions tracked
- [ ] Conversion events tracked
- [ ] Error events tracked
- [ ] Page views tracked
- [ ] No PII in tracking data
- [ ] Consistent event naming

**Problematic patterns:**

```typescript
// BAD: No tracking on important action
async function handlePurchase() {
  await submitOrder(order);
  navigate('/confirmation');  // Lost the conversion data!
}

// BAD: PII in tracking
analytics.track('purchase', {
  email: user.email,  // PII!
  creditCard: order.cardNumber  // Sensitive data!
});

// GOOD: Proper event tracking
async function handlePurchase() {
  await submitOrder(order);
  analytics.track('purchase_completed', {
    orderId: order.id,
    total: order.total,
    itemCount: order.items.length,
    paymentMethod: 'credit_card',  // Generic, no PII
  });
  navigate('/confirmation');
}
```

### 5.2 A/B Testing Readiness

**Search:**
```
Grep: experiment|variant|feature.*flag|abTest|useExperiment|getVariant
```

**Check for:**
- [ ] Feature flag infrastructure
- [ ] Variant assignment tracking
- [ ] Experiment exposure logged
- [ ] Consistent user experience per session

---

## 6. Performance Impact on UX

### 6.1 Perceived Performance

**Search:**
```
Grep: lazy|Suspense|dynamic|prefetch|preload|priority
```

**Check for:**
- [ ] Above-the-fold content prioritized
- [ ] Images lazy loaded
- [ ] Critical CSS inlined
- [ ] Font loading optimized
- [ ] Skeleton loaders for perceived speed

### 6.2 Interaction Responsiveness

**Check for:**
- [ ] Buttons respond immediately (< 100ms)
- [ ] No janky scrolling
- [ ] Animations at 60fps
- [ ] No layout shifts

**Problematic patterns:**

```typescript
// BAD: Blocking operation on click
<button onClick={() => {
  const result = expensiveCalculation();  // Blocks UI!
  setResult(result);
}}>
  Calculate
</button>

// GOOD: Non-blocking with feedback
<button onClick={async () => {
  setLoading(true);
  // Defer to next tick to show loading state
  await new Promise(r => setTimeout(r, 0));
  const result = await expensiveCalculation();
  setResult(result);
  setLoading(false);
}}>
  {loading ? 'Calculating...' : 'Calculate'}
</button>
```

---

## 7. Mobile Experience

### 7.1 Responsive Design

**Search:**
```
Grep: @media|breakpoint|mobile|tablet|responsive|useMediaQuery
```

**Check for:**
- [ ] Mobile-first approach
- [ ] Touch targets >= 44x44px
- [ ] No horizontal scroll
- [ ] Forms optimized for mobile
- [ ] Images responsive

### 7.2 Touch Interactions

**Check for:**
- [ ] Touch-friendly interactions
- [ ] Swipe gestures where appropriate
- [ ] No hover-only interactions
- [ ] Pull-to-refresh where expected

---

## 8. Offline Behavior

### 8.1 Offline Handling

**Search:**
```
Grep: navigator\.onLine|offline|serviceWorker|cache|IndexedDB|localStorage
```

**Check for:**
- [ ] Offline state communicated
- [ ] Critical data cached
- [ ] Actions queued when offline
- [ ] Sync on reconnect

**Problematic patterns:**

```typescript
// BAD: No offline handling
async function saveNote(note) {
  await api.saveNote(note);  // Fails silently if offline
}

// GOOD: Offline-aware
async function saveNote(note) {
  if (!navigator.onLine) {
    await offlineQueue.add('saveNote', note);
    showToast('Saved offline. Will sync when connected.');
    return;
  }
  await api.saveNote(note);
}
```

---

## 9. Feature Flags

### 9.1 Feature Flag Implementation

**Search:**
```
Grep: feature.*flag|featureFlag|isEnabled|useFeature|getFlag|LaunchDarkly|Unleash|Split
```

**Check for:**
- [ ] New features behind flags
- [ ] Flags cleanly removable
- [ ] Default states sensible
- [ ] Flag evaluation logged

---

## 10. Tech-Stack Specific UX

### 10.1 React

**Search:**
```
Grep: useState|useEffect|useMemo|useCallback|React\.memo|Suspense
```

**Check for:**
- [ ] Loading states with Suspense
- [ ] Error boundaries
- [ ] Proper memoization for performance
- [ ] Controlled form components

### 10.2 Vue

**Search:**
```
Grep: v-if|v-show|v-model|computed|watch
```

**Check for:**
- [ ] v-show vs v-if appropriate
- [ ] Loading states
- [ ] Transition animations

### 10.3 Angular

**Search:**
```
Grep: \*ngIf|\*ngFor|async pipe|loading|trackBy
```

**Check for:**
- [ ] Async pipe for observables
- [ ] trackBy for lists
- [ ] Loading indicators

---

## 11. Severity Classification

### Critical
- Feature completely broken
- Data loss possible
- Security vulnerability affecting users
- Accessibility blocker (no keyboard access)

### High
- Major UX issue affecting core flow
- Missing critical error handling
- Missing accessibility for key features
- i18n missing for main content

### Medium
- UX friction in secondary flows
- Missing loading states
- Minor accessibility issues
- Performance impacting UX

### Low
- UX polish items
- Minor copy improvements
- Edge case handling
- Nice-to-have features

### Info
- Suggestions for enhancement
- Alternative approaches
- Future considerations

---

## 12. Output Format

For each finding:

```
FINDING: [PROD01] Descriptive Title
SEVERITY: Critical|High|Medium|Low|Info
CATEGORY: Completeness|UX|Accessibility|i18n|Analytics|Performance|Mobile|Offline|FeatureFlags
FILE: path/to/file.ext:lineNumber
DESCRIPTION: What the product/UX issue is
USER_IMPACT: How this affects users
CODE:
```language
// Current implementation
```
SUGGESTION: Recommended improvement
```language
// Improved implementation
```
RATIONALE: Why this matters for product quality
```

---

## 13. Product Review Checklist

- [ ] Feature complete (all acceptance criteria)
- [ ] Empty/zero/loading states handled
- [ ] Error states user-friendly
- [ ] Success feedback provided
- [ ] Accessible to all users
- [ ] Internationalization ready
- [ ] Analytics tracking implemented
- [ ] Performance acceptable
- [ ] Mobile experience good
- [ ] Offline behavior graceful
- [ ] Feature flags in place for rollout
