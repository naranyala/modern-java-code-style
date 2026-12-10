# Modern Java, Beautifully Made

A practical catalog of Java code that is small, explicit, expressive, and designed to remain easy to change.

Modern Java is not a collection of clever tricks. It uses the type system to make invalid states unrepresentable, data-oriented types to describe the domain, streams and records to remove ceremony, and clear boundaries to keep complexity manageable.

> **Baseline:** examples use modern Java (21+). Not every feature is available on older LTS releases.
>
> **Version note:** Java evolves every six months. This catalog uses features finalized in Java 21 or earlier unless a section labels a feature preview/incubator. Check your project's configured toolchain, not just the JDK installed on your machine.

## The shape of good Java

| Prefer | Avoid |
|---|---|
| Small types with one clear responsibility | God classes and utility junk drawers |
| Immutable data at boundaries | Mutable objects shared across threads |
| Domain types over primitive or `String` soup | `String` parameters for IDs, states, and formats |
| Explicit errors and optional absence | `null`, sentinel values, and swallowed exceptions |
| Composition and interfaces | Deep inheritance and framework-heavy abstractions |
| Reading code as a sequence of intentions | Clever one-liners and procedural streams |
| Tests that describe behavior | Tests that duplicate implementation details |

## Contents

- **Modeling:** [immutable domain data](#1-design-immutable-domain-data), [value types](#2-replace-primitive-obsession), [closed alternatives](#3-model-alternatives-explicitly), [absence](#4-be-precise-about-absence), [construction](#5-build-fluent-apis-without-hiding-work), [collections](#14-treat-collections-as-contracts), [generics](#15-use-generics-to-encode-relationships), [equality and identity](#31-define-equality-and-ordering-deliberately)
- **Language and APIs:** [language features](#13-choose-the-right-language-feature), [strings and numbers](#16-make-strings-and-numbers-intentional), [time and localization](#17-handle-dates-time-and-localization-correctly), [public APIs](#18-design-methods-and-public-apis-for-callers), [lambdas](#19-use-lambdas-and-functional-interfaces-with-restraint), [inheritance](#30-prefer-composition-and-purposeful-inheritance), [annotations and reflection](#32-use-annotations-and-reflection-deliberately)
- **Runtime and boundaries:** [streams](#6-use-streams-for-transformation-not-mutation), [resources](#7-make-resources-self-closing), [concurrency](#8-write-modern-concurrent-code), [errors](#20-design-error-handling-as-part-of-the-api), [I/O](#21-use-io-apis-that-preserve-intent), [persistence](#22-keep-persistence-and-serialization-at-the-boundary), [security](#23-secure-the-defaults), [modules](#27-think-about-modules-and-compatibility), [observability](#28-observe-behavior-without-leaking-data)
- **Delivery:** [architecture](#9-preserve-an-intentional-package-boundary), [tests](#11-make-tests-read-like-specifications), [configuration](#12-keep-configuration-boring), [testing strategy](#25-make-tests-trustworthy), [builds](#26-treat-build-and-runtime-configuration-as-code), [frameworks](#29-choose-frameworks-by-need), [documentation and style](#33-write-code-for-the-next-reader), [JVM performance](#34-measure-and-manage-runtime-costs), [anti-patterns](#the-modern-java-anti-patterns-index)

## 1. Design immutable domain data

Records are compact descriptions of data. Use them for DTOs, value objects, and requests whose fields should remain read-only.

```java
public record Money(BigDecimal amount, Currency currency) {
    public Money {
        Objects.requireNonNull(amount);
        Objects.requireNonNull(currency);
        if (amount.signum() < 0) {
            throw new IllegalArgumentException("Amount cannot be negative");
        }
    }

    public Money plus(Money other) {
        if (!currency.equals(other.currency())) {
            throw new IllegalArgumentException("Currencies differ");
        }
        return new Money(amount.add(other.amount()), currency);
    }
}
```

**Good**

- Validate invariants in compact constructors.
- Keep derived values and domain operations in the same type.
- Return defensive copies or immutable collections when exposing state.

**Avoid**

- A record that exists only to expose every field of a database row.
- Business logic spread across controllers, repositories, and helpers.
- A mutable `Date`, collection, or nested object inside an otherwise immutable record.

## 2. Replace primitive obsession

When a value has meaning beyond a primitive, give it a type.

```java
public record CustomerId(long value) {
    public CustomerId {
        if (value <= 0) {
            throw new IllegalArgumentException("Customer ID must be positive");
        }
    }
}

public record EmailAddress(String value) {
    public EmailAddress {
        Objects.requireNonNull(value);
        if (value.isBlank()) throw new IllegalArgumentException("Email address is required");
    }
}
```

This checks only that a value is present. Email syntax, deliverability, and ownership are separate concerns; a small regular expression cannot reliably prove that an address is valid.

This makes accidental parameter swaps impossible:

```java
// Clear and type-safe
accountFor(customerId, emailAddress);

// Easy to mix up
accountFor("customer-123", "alice@example.com");
```

**Avoid** booleans and unbounded strings used as method arguments when a named enum or value object better expresses the contract.

## 3. Model alternatives explicitly

Sealed interfaces and records describe a closed set of possibilities while keeping domain transitions readable.

```java
public sealed interface PaymentResult
        permits PaymentResult.Approved, PaymentResult.Declined, PaymentResult.Unavailable {

    record Approved(String transactionId) implements PaymentResult {}
    record Declined(String reason) implements PaymentResult {}
    record Unavailable(String provider, Throwable cause) implements PaymentResult {}
}

String message = switch (result) {
    case PaymentResult.Approved approved ->
        "Paid: " + approved.transactionId();
    case PaymentResult.Declined declined ->
        "Payment declined: " + declined.reason();
    case PaymentResult.Unavailable unavailable ->
        "Provider " + unavailable.provider() + " is temporarily unavailable";
};
```

**Good**

- Use sealed types when every subtype is known and should be handled locally.
- Use pattern matching to make each branch explicit.
- Preserve the original exception when it is diagnostically useful.

**Avoid**

- Exceptions as ordinary control flow for predictable domain states.
- Large `if/else` chains that test class names or string codes.
- Empty catch blocks and broad `catch (Exception)` clauses without a recovery policy.

## 4. Be precise about absence

`Optional` belongs to return values and data lookups. It should not become a blanket replacement for `null`.

```java
Optional<Customer> customer = customerRepository.findById(customerId);

String name = customer
    .map(Customer::displayName)
    .orElse("Guest");
```

**Avoid**

- `Optional` fields, parameters, setters, or collections.
- `.get()` without an absence check.
- `.orElse(loadExpensiveFallback())` when only `.orElseGet(...)` prevents unnecessary work.
- `null`-checks scattered across a domain model.

## 5. Build fluent APIs without hiding work

Static factories and builders can turn construction into a readable, constrained operation.

```java
public static RetryPolicy exponentialBackoff(int attempts) {
    if (attempts < 1) {
        throw new IllegalArgumentException("At least one attempt is required");
    }
    return new RetryPolicy(attempts, Duration.ofMillis(100), 2.0);
}
```

Prefer a fluent API only when a sequence has a genuine domain meaning. Do not chain methods merely to make simple code look sophisticated.

**Avoid**

- Constructors with eight unexplained parameters.
- Boolean and numeric arguments that have no local meaning.
- A builder that permits every combination even though the domain forbids many of them.
- `setX`, `setY`, `setZ` methods as a substitute for constructor validation.

## 6. Use streams for transformation, not mutation

Streams are beautiful when the pipeline describes a data transformation and the result is an immutable value.

```java
Map<Region, List<Customer>> customersByRegion = customers.stream()
    .filter(Customer::isActive)
    .collect(Collectors.groupingBy(
        Customer::region,
        Collectors.toUnmodifiableList()
    ));
```

**Good**

- Filter, map, flat-map, partition, group, and reduce.
- Use clear variables or small helper methods for complex mappings.
- Return unmodifiable results when appropriate.

**Avoid**

- Mutating external collections inside `forEach`.
- Side effects hidden in `map`.
- Deeply nested streams with lambda bodies full of conditionals.
- `.collect(toList())` for a long-lived result when immutability matters.

## 7. Make resources self-closing

Try-with-resources keeps cleanup attached to acquisition.

```java
try (var input = Files.newInputStream(path);
     var reader = new BufferedReader(new InputStreamReader(input, UTF_8))) {
    return reader.lines()
        .filter(line -> !line.isBlank())
        .toList();
}
```

**Avoid**

- `close()` calls after work that may throw.
- Catching `IOException` and returning a success-like default without context.
- Creating your own resource wrapper unless Java's existing abstractions are insufficient.

## 8. Write modern concurrent code

Favor tasks and structured lifetimes over manually managed threads.

```java
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    List<CompletableFuture<Customer>> tasks = ids.stream()
        .map(id -> CompletableFuture.supplyAsync(() -> loadCustomer(id), executor))
        .toList();

    CompletableFuture.allOf(tasks.toArray(CompletableFuture[]::new)).join();
    return tasks.stream()
        .map(CompletableFuture::join)
        .toList();
}
```

Virtual threads are usually excellent for I/O-heavy workloads. They do not remove the need for bounded concurrency, backpressure, locking design, or connection limits.

**Avoid**

- Calling `Thread.sleep` as synchronization.
- Sharing mutable state through `HashMap`, `ArrayList`, or a mutable bean.
- Using `Future#get` when the surrounding API does not deliberately block.
- Catching `InterruptedException` and continuing without restoring the interrupt.

```java
try {
    latch.await();
} catch (InterruptedException exception) {
    Thread.currentThread().interrupt();
    throw new TaskInterruptedException("Task interrupted", exception);
}
```

## 9. Preserve an intentional package boundary

Organize code around capabilities or domains, not only implementation roles.

```text
orders/
├─ api/
│  ├─ PlaceOrder.java
│  └─ OrderResponse.java
├─ domain/
│  ├─ Order.java
│  ├─ OrderId.java
│  └─ OrderLine.java
├─ application/
│  └─ PlaceOrderHandler.java
└─ persistence/
   └─ JdbcOrderRepository.java
```

**Good**

- Package-private types for implementation details.
- Public APIs that describe capabilities.
- Dependencies pointing inward toward the domain.

**Avoid**

- `controller`, `service`, `repository`, and `util` packages that contain unrelated domains.
- Public fields, setters, and constructors used to patch encapsulation leaks.
- One package importing every other package at every level.

## 10. Use exceptions for exceptional failures

Choose one exception style consistently for an application boundary and preserve enough context to diagnose failures.

```java
public Customer load(CustomerId id) {
    try {
        return database.load(id);
    } catch (CustomerNotFoundException exception) {
        throw new NoSuchCustomerException(id, exception);
    } catch (SQLException exception) {
        throw new CustomerStorageException("Could not load " + id, exception);
    }
}
```

**Avoid**

- `throw new RuntimeException("Error")`.
- Returning `null` after an exception.
- Chained generic exceptions that lose the operation and subject.
- Checked exceptions across public APIs that add no useful recovery information.

## 11. Make tests read like specifications

```java
@Test
void declines_payment_when_currency_is_not_supported() {
    var result = paymentService.pay(
        new Money(BigDecimal.TEN, EUR),
        UNSUPPORTED_CARD
    );

    assertInstanceOf(PaymentResult.Declined.class, result);
}
```

Use Arrange-Act-Assert or Given-When-Then consistently. Assert observable behavior and domain values, not private fields or every interaction a test double received.

**Avoid**

- Tests named `test1`, `testPayment`, or `shouldWork`.
- Massive setup methods that obscure the scenario.
- Mocking every dependency in a unit test.
- Timing-based assertions for concurrency behavior.

## 12. Keep configuration boring

Read configuration once, validate it early, and pass typed configuration into the application.

```java
public record DatabaseConfig(String jdbcUrl, Duration timeout) {
    public DatabaseConfig {
        Objects.requireNonNull(jdbcUrl);
        Objects.requireNonNull(timeout);
        if (timeout.isNegative() || timeout.isZero()) {
            throw new IllegalArgumentException("Timeout must be positive");
        }
    }
}
```

**Avoid**

- Environment variable reads scattered through business logic.
- Secret values in source or test fixtures.
- Silent defaults that hide a deployment mistake.
- Global mutable configuration.

## 13. Choose the right language feature

Modern Java has several concise features. Use each to express a real invariant or simplify a common pattern, not merely because it is new.

### `var`: local inference, not dynamic typing

`var` is statically typed and works only for local variables with an initializer.

```java
var customers = customerRepository.findActiveCustomers();
var deadline = Instant.now().plus(timeout);
```

Use it when the initializer makes the type obvious. Keep the explicit type when it conveys useful intent, especially for numeric literals, public APIs, or generic factory calls.

**Avoid**

- `var` for fields, method parameters, or return types.
- `var` when the inferred type is obscure or unexpectedly broad.
- Replacing a clear type with a cryptic variable name just to save a few characters.

### Text blocks: readable multiline text

```java
String query = """
    SELECT id, display_name
    FROM customer
    WHERE status = ?
    ORDER BY display_name
    """;
```

Text blocks are useful for SQL, JSON fixtures, and templates. They do not escape values or make string-concatenated SQL safe; use parameterized queries.

### Enums: finite, named choices

```java
public enum ShipmentStatus {
    PENDING,
    IN_TRANSIT,
    DELIVERED,
    RETURNED
}
```

Use enums instead of magic strings or integers for a fixed set of choices. Do not rely on `ordinal()` for persistence or wire formats; enum order can change.

### Pattern matching and `switch`

Use pattern matching when the behavior genuinely varies by type, and keep switches exhaustive when the alternatives are closed.

```java
static String describe(Object value) {
    return switch (value) {
        case null -> "missing";
        case String text when !text.isBlank() -> text;
        case String ignored -> "blank";
        case Integer number -> "number: " + number;
        default -> "other";
    };
}
```

Pattern matching for `switch` was finalized in Java 21. Guarded patterns use `when`; avoid clever guards that make branch ordering hard to reason about.

### Preview and incubator features

Preview features require explicit compiler and runtime flags and may change or disappear. Structured concurrency and string templates, for example, have been preview features in some releases. Adopt them only when the team accepts the upgrade and operational cost; do not make a library's stable API depend on preview syntax.

## 14. Treat collections as contracts

Choose a collection based on its semantics, then expose the least mutable view the caller needs.

```java
public record ShoppingCart(List<CartLine> lines) {
    public ShoppingCart {
        lines = List.copyOf(lines);
    }
}
```

`List.copyOf`, `Set.copyOf`, and `Map.copyOf` return unmodifiable collections and reject null elements, keys, or values. They are shallow: mutable elements remain mutable.

**Choose deliberately**

- `List`: ordered sequence; duplicates are meaningful or allowed.
- `Set`: uniqueness; use an implementation whose ordering behavior matches the contract.
- `Map`: lookup by key; document whether iteration order matters.
- Queue/deque: work ordering, FIFO/LIFO, or bounded producer-consumer handoff.
- `EnumSet` / `EnumMap`: compact, clear choices when keys are enums.

**Avoid**

- Returning a live mutable internal collection.
- Depending on incidental iteration order from `HashMap` or `HashSet`.
- Using arrays or comma-delimited strings as a collection API.
- Assuming an unmodifiable collection makes its elements immutable.

Use `List.of(...)` and `Map.of(...)` for small fixed values. For incremental construction, use a local mutable collection and publish an immutable copy rather than adding a general-purpose mutable builder without need.

## 15. Use generics to encode relationships

Generics make the relationship between inputs and outputs explicit.

```java
static <T> T requireValue(
        Optional<T> value,
        Supplier<? extends RuntimeException> error) {
    return value.orElseThrow(error);
}
```

Prefer meaningful type parameters (`T`, `K`, `V`, or domain-specific names when helpful). Use bounded wildcards when they clarify variance: producers are `? extends T`; consumers are `? super T`.

```java
static <T> void copy(List<? extends T> source, List<? super T> destination) {
    for (T value : source) {
        destination.add(value);
    }
}
```

**Avoid**

- Raw types such as `List` instead of `List<Customer>`.
- `Object` plus casts where a type parameter would express the contract.
- Unnecessary generic methods that make call sites harder to read.
- Unchecked casts and `@SuppressWarnings` without a narrow, documented reason.

Java generics are erased at runtime. Do not expect `new T()`, `instanceof List<String>`, or overloads that differ only by generic type arguments to work.

## 16. Make strings and numbers intentional

### Strings

Use `StringBuilder` for repeated concatenation in a loop; ordinary `+` is clear for a small fixed expression. Use `String.formatted(...)` or `String.format(...)` for presentation, not as a substitute for parameter binding.

**Avoid**

- Using strings as the universal representation for IDs, dates, status, or money.
- Comparing user-facing text with `==`; use a deliberate equality and normalization policy.
- Building SQL, shell commands, or HTML by concatenating untrusted input.
- Depending on the default locale, charset, or timezone.

### Numbers and money

Use `BigDecimal` for decimal arithmetic where exact decimal behavior matters, typically money. Define scale and rounding explicitly at the business boundary.

```java
BigDecimal tax = subtotal
    .multiply(taxRate)
    .setScale(2, RoundingMode.HALF_EVEN);
```

Use `long` for counts that can exceed `int`, and checked arithmetic (`Math.addExact`, `multiplyExact`) when overflow must be detected. Floating-point is appropriate for many measurements and scientific calculations, but binary floating-point does not exactly represent most decimal fractions.

**Avoid**

- `new BigDecimal(0.1)` for decimal literals; prefer `BigDecimal.valueOf(0.1)` or a string.
- Comparing `BigDecimal` with `equals` when numeric comparison is intended; `compareTo` treats `1.0` and `1.00` as equal.
- Silent overflow or lossy narrowing conversions.
- Currency amounts without a currency and rounding policy.

## 17. Handle dates, time, and localization correctly

Use `java.time`; distinguish machine time from human calendar concepts.

- `Instant`: a point on the UTC timeline.
- `LocalDate`, `LocalTime`, `LocalDateTime`: local calendar values without a timezone.
- `ZonedDateTime`: a local date-time with a timezone and daylight-saving rules.
- `Duration`: elapsed time.
- `Period`: calendar-based years, months, or days.

Inject a `Clock` when code needs “now” so tests can control time.

```java
public final class ExpiryPolicy {
    private final Clock clock;

    public ExpiryPolicy(Clock clock) {
        this.clock = Objects.requireNonNull(clock);
    }

    public boolean isExpired(Instant expiry) {
        return !expiry.isAfter(clock.instant());
    }
}
```

**Avoid**

- `java.util.Date` and `Calendar` in new domain APIs.
- Storing a local date-time where the business meaning is an instant.
- Assuming a day is always 24 hours or that timezone offsets never change.
- Parsing or formatting with the machine's default locale/timezone.
- Using `SimpleDateFormat` across threads.

Use `Locale` and `NumberFormat` for user-facing text. Use stable, explicit formats for protocols and persistence.

## 18. Design methods and public APIs for callers

Make contracts clear through names, types, visibility, and documentation.

```java
public interface CustomerDirectory {
    Optional<Customer> find(CustomerId id);

    /**
     * Creates a customer with the supplied, already-validated profile.
     *
     * @throws DuplicateEmailException if the email is already registered
     */
    CustomerId create(CustomerProfile profile);
}
```

**Good**

- Keep APIs small; expose capabilities, not implementation steps.
- Use package-private visibility by default and widen only when required.
- Make nullability, ownership, failure behavior, and thread-safety expectations explicit.
- Prefer overloads or named parameter types when callers need meaningfully different operations.
- Preserve compatibility deliberately for published libraries.

**Avoid**

- Public mutable fields and public setters for every property.
- A method with many booleans or positional values that are easy to swap.
- Leaking internal implementation types into public signatures.
- Catch-all APIs that take `Object`, `Map<String, Object>`, or arbitrary strings.
- Adding interfaces that have no boundary, substitution, or testability benefit.

Document *why* a public API has surprising behavior. Avoid comments that merely repeat the method name or code.

## 19. Use lambdas and functional interfaces with restraint

Lambdas are especially effective when behavior is short and local.

```java
Comparator<Customer> byName =
    Comparator.comparing(Customer::displayName)
        .thenComparing(Customer::id);
```

Use standard functional interfaces (`Predicate`, `Function`, `Consumer`, `Supplier`, `UnaryOperator`) when they fit. Create a named interface when it expresses a domain capability or needs a richer contract.

**Avoid**

- A lambda so long that it needs its own explanation.
- Capturing mutable state or performing side effects in a transformation.
- Treating `Function<T, R>` as a replacement for a well-named domain method.
- Overusing `Optional.map` and `flatMap` to build unreadable chains.

## 20. Design error handling as part of the API

Handle an error where the code has enough information to recover, translate, or add useful context. Otherwise let it propagate.

**Good**

- Validate caller input at the boundary, then rely on established invariants internally.
- Catch a specific exception at a layer with a recovery policy.
- Preserve the cause when translating an exception.
- Include safe diagnostic context, such as an operation and non-sensitive identifier.
- Use try-with-resources and preserve suppressed exceptions.

**Avoid**

- Logging and rethrowing the same failure at every layer.
- Returning `null`, `false`, or an empty collection to disguise a failure.
- Catching `Throwable`; it includes VM errors that applications generally cannot recover from.
- Putting secrets or personal data in exception messages and logs.
- Using exceptions for routine branching.

For batch operations, make partial-success semantics explicit. For retries, retry only failures that may recover, bound attempts and total time, add backoff/jitter where appropriate, and ensure the operation is safe to repeat.

## 21. Use I/O APIs that preserve intent

Use `Path` and `Files` for filesystem work, explicit charsets for text, and buffering when processing larger inputs.

```java
List<String> lines = Files.readAllLines(path, StandardCharsets.UTF_8);
```

For large files, stream lines and close the stream:

```java
try (Stream<String> lines = Files.lines(path, StandardCharsets.UTF_8)) {
    return lines.filter(line -> !line.isBlank()).toList();
}
```

Prefer `Path.resolve` over manual path concatenation. Treat paths, filenames, and network addresses as untrusted input when crossing a security boundary.

**Avoid**

- Assuming the platform default charset is UTF-8.
- Loading an unbounded file or response fully into memory.
- Constructing paths by concatenating separators.
- Swallowing `IOException` or converting it into an unexplained empty result.
- Using `available()` to determine total stream length.

For HTTP clients, set connection/request timeouts, bound response sizes, handle status codes deliberately, and close response bodies. Reuse an appropriately configured `HttpClient` rather than creating one per request.

```java
private static final HttpClient HTTP = HttpClient.newBuilder()
    .connectTimeout(Duration.ofSeconds(2))
    .followRedirects(HttpClient.Redirect.NORMAL)
    .build();

static HttpResponse<InputStream> get(URI uri) throws IOException, InterruptedException {
    var request = HttpRequest.newBuilder(uri)
        .timeout(Duration.ofSeconds(5))
        .GET()
        .build();
    return HTTP.send(request, HttpResponse.BodyHandlers.ofInputStream());
}
```

The caller must close the returned response body, check the status code, and enforce a body-size limit while reading. For a known-small response, a string body handler is simpler; do not use it for an unbounded response.

## 22. Keep persistence and serialization at the boundary

Persistence models, wire payloads, and domain objects have different jobs. Translate between them where the boundary is explicit.

- Use prepared statements for SQL values; parameters do not generally substitute table or column identifiers.
- Give transactions a clear start, commit, rollback, and resource lifecycle.
- Use schema migrations as the source of truth for database evolution.
- Validate external data before it enters the domain.
- Version durable or public formats and define compatibility expectations.

**Avoid**

- Java native object serialization for new external or durable formats.
- Treating database-generated values as trusted domain invariants.
- Building SQL with user-controlled string concatenation.
- Returning persistence entities directly as public API responses by default.
- Relying on reflection-based magic without knowing its compatibility and security implications.

```java
String sql = "SELECT id, display_name FROM customer WHERE id = ?";
try (var statement = connection.prepareStatement(sql)) {
    statement.setLong(1, customerId.value());
    try (var rows = statement.executeQuery()) {
        if (!rows.next()) {
            return Optional.empty();
        }
        return Optional.of(new Customer(
            new CustomerId(rows.getLong("id")),
            rows.getString("display_name")
        ));
    }
}
```

Bind values rather than interpolating them into SQL, and close both the statement and result set. A transaction should wrap related writes when they must succeed or fail together.

## 23. Secure the defaults

Security is a property of boundaries and operational choices, not a single library call.

- Keep credentials out of source, logs, test snapshots, and exception messages.
- Use parameterized SQL and context-appropriate output encoding.
- Validate and constrain untrusted input at entry points; use allowlists where the domain permits.
- Apply least privilege to filesystem, database, network, and process access.
- Use established cryptographic libraries and protocols; do not design your own cryptography.
- Use `SecureRandom` for security-sensitive randomness, not `Random`.
- Verify TLS certificates; do not disable certificate or hostname checks to “fix” connectivity.
- Set limits for request sizes, timeouts, decompression, and concurrent work.
- Keep dependencies and the JDK updated; review dependency provenance and advisories.

**Avoid** logging authorization headers, tokens, passwords, private keys, or sensitive personal data. Redact deliberately and test the redaction boundary.

```java
byte[] token = new byte[32];
new SecureRandom().nextBytes(token);
```

Use the resulting bytes as random material only where the relevant protocol expects them; do not invent a token format or cryptographic scheme. Prefer a vetted API that creates the specific credential or key type your application needs.

## 24. Make concurrency policy explicit

Concurrency correctness is more than choosing a thread type. Define ownership, cancellation, limits, and failure propagation.

- Prefer immutable messages and ownership transfer over shared mutable state.
- Use `ConcurrentHashMap` only when concurrent map operations are actually needed; it does not make mutable values thread-safe.
- Use locks or atomic types for well-defined synchronization, and keep critical sections small.
- Use a bounded queue or semaphore when downstream capacity must be protected.
- Define cancellation and shutdown behavior for every long-lived task.
- Measure contention and throughput under realistic load.

```java
private final Semaphore databaseSlots = new Semaphore(20);

Customer load(CustomerId id) throws InterruptedException {
    databaseSlots.acquire();
    try {
        return repository.load(id);
    } finally {
        databaseSlots.release();
    }
}
```

The permit is released even when the load fails. Choose the limit from downstream capacity, and decide whether waiting callers should block, time out, or be rejected.

Virtual threads make blocking I/O cheaper to scale; they do not increase database connections, remote-service quotas, CPU capacity, or memory. Put explicit limits around scarce downstream resources.

Structured concurrency can make task lifetimes easier to reason about, but API status varies by JDK release. Check whether the version in use is preview before adopting it.

## 25. Make tests trustworthy

Test at the level where behavior is meaningful: fast unit tests for domain rules, integration tests for real boundaries, and a small number of end-to-end tests for critical flows.

- Name tests for behavior and condition.
- Prefer deterministic fixtures and injected `Clock`, randomness, and I/O boundaries.
- Test boundary values, invalid input, failure paths, and compatibility requirements.
- Use property-based testing when broad input spaces or invariants justify it.
- Use test doubles to isolate a true boundary, not to mock every method call.
- Keep tests independent, repeatable, and safe to run in parallel.
- Use assertions that identify the observed and expected values clearly.

**Avoid**

- Tests that depend on wall-clock timing, test order, shared external accounts, or hidden machine state.
- Verifying private implementation details instead of public behavior.
- Catching exceptions in tests and then forgetting to assert that one occurred.
- Excessive mocking that makes tests pass while integration is broken.

```java
@Test
void rejects_a_non_positive_customer_id() {
    var exception = assertThrows(
        IllegalArgumentException.class,
        () -> new CustomerId(0)
    );

    assertEquals("Customer ID must be positive", exception.getMessage());
}
```

## 26. Treat build and runtime configuration as code

Use a reproducible build with an explicit Java toolchain and a deliberate dependency policy. Maven and Gradle are both mature choices; pick one that fits the project and apply it consistently.

- Pin or constrain dependency versions and review transitive changes.
- Keep compiler release, test runtime, and production runtime expectations aligned.
- Separate development, test, and production configuration without committing secrets.
- Make startup validation fail clearly for invalid mandatory configuration.
- Keep compiler warnings visible; use static analysis and formatting consistently.
- Make the test suite and application runnable from documented commands.

**Avoid**

- Depending on whichever JDK happens to be first on a developer's `PATH`.
- Checking in generated build output or machine-specific IDE state.
- Unreviewed dependency upgrades and unused dependencies.
- Runtime configuration that silently falls back to unsafe or misleading defaults.
- Adding plugins and frameworks without a maintenance or feature reason.

```groovy
java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(21)
    }
}
```

This Gradle Groovy DSL snippet makes the compiler toolchain explicit; configure test and deployment runtimes consistently as well.

## 27. Think about modules and compatibility

The Java Platform Module System can enforce strong boundaries for applications and libraries with meaningful module ownership.

- Use modules when the project benefits from explicit dependencies and encapsulation.
- Export only packages intended as public API.
- Keep service-provider wiring explicit when using `uses` and `provides`.
- Consider classpath compatibility, reflection, and framework requirements before modularizing.

For libraries, treat public types and behavior as a compatibility promise. Avoid exposing implementation details, document supported JDKs, and test upgrades against representative downstream usage.

For applications, do not add a module descriptor just for ceremony if it complicates the build or runtime without improving boundaries.

```java
module com.example.orders {
    requires java.sql;

    exports com.example.orders.api;
    uses com.example.orders.spi.PaymentGateway;
}
```

Export only the API package. `uses` declares a service dependency; a provider module separately declares `provides ... with ...`.

## 28. Observe behavior without leaking data

Production diagnostics should help explain what happened without creating a second data exposure path.

- Use structured logs with stable event names and useful, bounded fields.
- Include correlation or trace identifiers across service boundaries.
- Record metrics for outcomes and resource saturation, not every unique user or request ID.
- Use traces to understand cross-service latency and failure paths.
- Distinguish expected business outcomes from operational failures.
- Keep log levels intentional; avoid emitting the same stack trace at every layer.

Do not use unbounded or sensitive values as metric labels. Avoid logging whole request/response bodies by default.

With SLF4J 2.x's fluent API, key-value fields can remain distinct from the message:

```java
logger.atInfo()
    .addKeyValue("order_id", orderId.value())
    .addKeyValue("outcome", "accepted")
    .log("Order processed");
```

Confirm that the configured logging backend preserves structured fields, and apply the same data-redaction rules to fields as to message text.

## 29. Choose frameworks by need

Frameworks can remove repetitive integration work, but they add lifecycle, conventions, dependencies, and upgrade obligations.

- Keep framework code near delivery and infrastructure boundaries.
- Prefer constructor injection and explicit dependencies.
- Keep domain rules callable without starting the entire framework where practical.
- Learn the framework's transaction, proxy, lifecycle, and exception semantics before relying on annotations.
- Upgrade dependencies regularly and test the actual packaged application.

**Avoid**

- Putting business rules in controllers, ORM callbacks, or framework configuration.
- Static service locators and global application contexts.
- Annotating every class “just in case.”
- Reactive stacks for code that is simpler and correct with ordinary blocking I/O.
- Treating an abstraction as useful merely because a framework provides it.

## 30. Prefer composition and purposeful inheritance

Composition makes dependencies and behavior visible. Inheritance is appropriate when the subtype truly is substitutable for its base type and the relationship is stable.

```java
public final class InvoiceService {
    private final TaxCalculator taxCalculator;

    public InvoiceService(TaxCalculator taxCalculator) {
        this.taxCalculator = Objects.requireNonNull(taxCalculator);
    }

    public Invoice invoice(Order order) {
        return Invoice.from(order, taxCalculator.calculateFor(order));
    }
}
```

**Good**

- Use interfaces at meaningful boundaries: a port, capability, or extension point.
- Prefer final classes for value-like or implementation types that should not be subclassed.
- Keep inheritance shallow and preserve every documented base-class contract.
- Use delegation when one type needs another type's behavior.

**Avoid**

- Extending a class only to reuse a few methods.
- Base classes with protected mutable state or surprising lifecycle hooks.
- Subclasses that override methods to disable behavior or strengthen preconditions.
- Interface-per-class patterns with no meaningful substitutability.

## 31. Define equality and ordering deliberately

Decide whether a type represents a value or an entity before defining equality. Records implement value-based `equals` and `hashCode` from their components, which is often right for value objects and often wrong for entities with identity that evolves over time.

- If overriding `equals`, also implement `hashCode` consistently.
- Keep equality stable while an object is a key in a hash-based collection.
- Define whether normalization is part of value equality (for example, case-insensitive identifiers).
- Ensure `compareTo` is consistent with `equals` when a sorted set or map relies on both.
- Use `Comparator.comparing(...).thenComparing(...)` for explicit ordering.

**Avoid**

- Comparing entities by every mutable field.
- Using reference equality (`==`) for objects when value equality is intended.
- Ordering by a localized display label when a stable machine order is needed.
- Treating database identity, business identity, and object identity as interchangeable.

```java
Comparator<Customer> displayOrder =
    Comparator.comparing(Customer::displayName, String.CASE_INSENSITIVE_ORDER)
        .thenComparingLong(customer -> customer.id().value());
```

The ID tie-breaker makes the order deterministic when display names compare equally. Choose a comparator consistent with the requirements of any `TreeSet` or `TreeMap` that uses it.

## 32. Use annotations and reflection deliberately

Use built-in annotations to communicate contracts and let the compiler help:

```java
@FunctionalInterface
interface CustomerLookup {
    Optional<Customer> find(CustomerId id);
}

final class CustomerLabel {
    private final CustomerId id;

    CustomerLabel(CustomerId id) {
        this.id = Objects.requireNonNull(id);
    }

    @Override
    public String toString() {
        return "Customer[" + id + "]";
    }
}
```

`@Override` catches signature mistakes. `@FunctionalInterface` verifies the single-abstract-method contract. Use `@SuppressWarnings` only on the smallest possible scope and explain why the warning is safe when that is not obvious.

Annotations can support frameworks, validation, serialization, or tooling, but their behavior depends on retention, targets, reflection, and framework lifecycle.

**Avoid**

- Reflection to bypass encapsulation when ordinary APIs suffice.
- Runtime annotation scanning for behavior that can be explicit and statically checked.
- Broad warning suppression at package or class level.
- Assuming an annotation itself enforces a rule; verify which component interprets it.

## 33. Write code for the next reader

Consistency is more valuable than personal formatting preference. Adopt the repository's formatter and naming conventions, and let automated tooling enforce mechanical rules.

- Use `UpperCamelCase` for types, `lowerCamelCase` for methods and variables, and `UPPER_SNAKE_CASE` for constants.
- Name booleans as predicates (`isActive`, `hasAccess`, `canRetry`) and methods as actions or queries.
- Keep methods focused; extract a helper when it names a meaningful operation or removes repeated logic.
- Keep nesting shallow with guard clauses when they clarify the main path.
- Use static imports sparingly; keep the origin of domain-specific names obvious.
- Document public contracts, thread-safety, units, side effects, and non-obvious constraints.
- Comment intent and trade-offs, not syntax that the code already explains.

**Avoid**

- Abbreviations, misleading names, and vague verbs such as `process` without context.
- Comments that contradict the code or are not maintained.
- A method split into many tiny helpers that obscure the flow.
- Dense one-line conditionals, deeply nested ternaries, and alignment-based formatting.
- Reformatting unrelated code in a behavior change.

## 34. Measure and manage runtime costs

The JVM optimizes hot code dynamically, so intuition about source-level speed is unreliable. Start with a representative workload and a measurable symptom.

- Use Java Flight Recorder (JFR) and the JVM's diagnostic tools to inspect CPU, allocation, locks, threads, and latency.
- Use JMH for isolated JVM microbenchmarks; account for warmup, forks, dead-code elimination, and realistic inputs.
- Profile end-to-end before optimizing a small method; network, storage, and serialization often dominate.
- Bound caches and queues, and define cache invalidation and ownership.
- Close resources promptly; avoid retaining large object graphs or unbounded static state.
- Measure memory and tail latency as well as average throughput.

**Avoid**

- Calling `System.gc()` as routine memory management.
- Using `finalize()`; it is deprecated for removal and is not a resource-management strategy.
- Keeping unbounded caches, thread locals, or task queues.
- Pooling ordinary objects or hand-optimizing loops without evidence.
- Assuming a microbenchmark predicts production behavior.

For a bounded, representative capture, Java Flight Recorder can be started from the command line:

```sh
java -XX:StartFlightRecording=filename=app.jfr,duration=60s -jar app.jar
```

Review the recording for sensitive data before sharing it, and prefer production-safe capture settings appropriate to the workload.

## The modern Java anti-patterns index

### Naming

- **Do not** name classes `Manager`, `Processor`, `Handler`, or `Util` unless their responsibility is genuinely that narrow.
- **Do not** abbreviate domain concepts (`CustMgr`, `TxnSvc`, `repo`).
- **Do not** include implementation details in names unless they communicate a real constraint.

### Data

- **Do not** expose mutable collections or nested mutable state.
- **Do not** use `Map<String, Object>` instead of a typed command or result.
- **Do not** confuse DTO, entity, domain, and API models just to reduce the number of classes.

### Control flow

- **Do not** return magic numbers or sentinel objects.
- **Do not** use exceptions for expected routing.
- **Do not** repeat the same defensive check in every method when constructor or factory validation is enough.

### Architecture

- **Do not** add interfaces before a second implementation or a real boundary requires one.
- **Do not** introduce dependency injection, reactive programming, or event-driven systems because they are fashionable.
- **Do not** let framework annotations define your domain model unless framework interoperability requires it.

### Performance

- **Do not** optimize before measuring.
- **Do not** replace clear domain code with micro-optimizations.
- **Do not** assume virtual threads, streams, or immutable collections are inherently faster.
- **Do not** benchmark with ad hoc loops and draw conclusions from one run; use a proper harness such as JMH for JVM microbenchmarks.
- **Do not** ignore allocation, I/O, contention, or database query shape while tuning syntax.

### Tooling and operations

- **Do not** leave compiler warnings, flaky tests, or dependency vulnerabilities unexplained.
- **Do not** deploy a different Java runtime than the one the application is tested against.
- **Do not** treat logs as a place for secrets or unlimited diagnostic payloads.
- **Do not** use preview features in production without accepting their compatibility and rollout implications.

## A final rule

Beautiful Java is not the densest Java.

It is code whose types explain the problem, whose data starts trustworthy and stays trustworthy, whose failures are honest, and whose next change is easy to locate.
