---
title: "Secure Coding Guidelines for Java SE"
source: "https://www.oracle.com/java/technologies/javase/seccodeguide.html"
author: Oracle
published: 2025-06
created: 2026-05-07
description: "Oracle's comprehensive security-specific coding guidelines for the Java programming language. Covers fundamentals, DoS prevention, confidentiality, injection, mutability, serialization, access control, and JNI security."
tags:
  - "java"
  - "security"
  - "coding-guidelines"
  - "oracle"
---

# Secure Coding Guidelines for Java SE

Document version: 11.0  
Last updated: June 2025

## Introducción

Java's architecture includes security mechanisms that help protect against hostile code, but following secure coding best practices remains necessary. The language is type-safe with automatic memory management and bounds-checking, making Java programs highly resistant to stack-smashing and buffer overflow attacks common in C/C++.

Estas guías cubren interacciones con código no confiable, límites de confianza, y principios de seguridad aplicables a todas las versiones de Java SE.

## 0 Fundamentals

### Guideline 0-0: Prefer obviously no flaws
Design code that does not require clever logic to see that it is safe.

### Guideline 0-1: Design APIs with security in mind
Retrofitting security into existing APIs is more difficult and error-prone. Making a class final prevents subclass method overrides that could compromise security.

### Guideline 0-2: Avoid duplication
Code and data duplication leads to inconsistency when changes aren't applied to all copies.

### Guideline 0-3: Restrict privileges (Principle of Least Privilege)
Run code with minimum required privileges. Use separate processes (JVMs) to isolate untrusted code. Decompose applications into services with different capabilities and permissions.

### Guideline 0-4: Establish trust boundaries
Data crossing trust boundaries must be sanitized and validated. Code ensuring boundary integrity must itself have assured integrity.

### Guideline 0-5: Minimize security checks
Java is primarily an object-capability language. Perform checks at defined points and return capability objects.

### Guideline 0-6: Encapsulate
Fields should be private, accessors avoided. Interfaces should form coherent behaviors.

### Guideline 0-7: Document security information
API docs should cover permissions, security exceptions, caller sensitivity, and pre/post conditions.

### Guideline 0-8: Secure third-party code
Track security updates for all dependencies. Understand security models of third-party libraries. Use dependency checking tools.

## 1 Denial of Service

### Guideline 1-1: Beware disproportionate resource usage
Common attacks:
- Large image sizes (SVG, fonts)
- Integer overflow in size checks
- Object graphs with memory requirements >> original data
- "Zip bombs" - highly compressed files
- "Billion laughs attack" - XML entity expansion
- Hash collision attacks (O(n) → O(n²))
- Catastrophic regex backtracking
- Java deserialization of malicious data
- Infinite loops from corner case data

### Guideline 1-2: Release resources in all cases
Use try-with-resources (Java 7+) or Execute Around Method pattern. Resources include files, locks, native memory.

### Guideline 1-3: Resource limit checks avoid integer overflow
Use `Math.addExact()`, `BigInteger`, or `Objects.checkFromIndexSize()` (Java 9+) for safe bounds checking.

### Guideline 1-4: Robust error/exception handling
Handle vs propagate exceptions appropriately. Long-running systems should catch `Throwable` at orchestration level, log, cleanup, and continue.

### Guideline 1-5: Avoid user input as hash keys
Untrusted data as HashMap/HashSet keys enables hash collision DoS attacks.

## 2 Confidential Information

### Guideline 2-1: Purge sensitive info from exceptions
Exceptions may reveal file paths, user names, system layout. Sanitize before propagating to callers.

### Guideline 2-2: Do not log highly sensitive information
SSNs, passwords should never reach log files. Use mutable structures (char arrays) and clear immediately.

### Guideline 2-3: Consider purging sensitive info from memory
Zero memory after use to narrow exposure window in core dumps, though VM/OS may leave copies.

## 3 Injection and Inclusion

### Guideline 3-1: Generate valid formatting
Use well-tested libraries instead of ad hoc code. Parse and canonicalize before validation.

### Guideline 3-2: Avoid dynamic SQL
Use `PreparedStatement` or `CallableStatement` instead of `Statement`.

### Guideline 3-3: XML/HTML generation requires care
Sanitize untrusted data to prevent XSS and XML Injection. Use libraries for sanitization.

### Guideline 3-4: Avoid untrusted data on command line
Platform-specific behavior is poorly documented. Use encoded arguments, temp files, or inherited channels.

### Guideline 3-5: Restrict XML inclusion
XXE attacks via DTDs, XInclude, XSLT. Use `FEATURE_SECURE_PROCESSING` and restrictive parser config.

### Guideline 3-6: Care with BMP files
BMP may reference local ICC files. Avoid BMP or reduce privileges.

### Guideline 3-7: Disable HTML in Swing components
Set `"html.disable"` client property to `Boolean.TRUE`.

### Guideline 3-8: Take care interpreting untrusted code
Scripts, XSLT extensions, JavaBeans persistence, RMI, LDAP, SQL, JNDI, annotation processors can all execute untrusted code.

### Guideline 3-9: Prevent exceptional floating point injection
Sanitize NaN and Infinity values from untrusted input. Use `Double.isNaN()` and `Double.isInfinite()`.

## 4 Accessibility and Extensibility

### Guideline 4-1: Limit accessibility
Declare classes package-private unless part of published API. Seal packages in JAR manifest.

### Guideline 4-2: Use modules to hide internal packages
Export only API packages. Non-exported packages are hidden even from reflection. Use `--add-exports` and `--add-opens` minimally.

### Guideline 4-4: Limit ClassLoader exposure
Access enables class access, resource URL retrieval, assertion status changes.

### Guideline 4-5: Limit extensibility
Design for inheritance or declare final. Use sealed classes (Java 15+) with `permits` clauses.

### Guideline 4-6: Superclass affects subclass behavior
New superclass methods can break subclass assumptions. Prefer composition over inheritance.

## 5 Input Validation

### Guideline 5-1: Validate inputs
Validate from untrusted sources before use. Validate early AND before security-sensitive use.

### Guideline 5-2: Validate output from untrusted objects
Upcall return values should be validated. TOCTOU issues with ClassLoader.loadClass().

### Guideline 5-3: Define wrappers around native methods
Native methods should be private, exposed via Java wrapper that validates input.

### Guideline 5-4: Verify API validation behavior
Don't assume APIs validate input unless documented. Test behavior. Account for API discrepancies.

## 6 Mutability

### Guideline 6-1: Prefer immutability
Immutable classes prevent mutable object issues. Use builders for construction.

### Guideline 6-2: Create copies of mutable output values
Return copies, not internal references.

### Guideline 6-3: Create safe copies of mutable input values
Copy untrusted mutable inputs before use. Prevents TOCTOU exploits.

### Guideline 6-4: Support copy for mutable classes
Provide copy constructors or static creation methods. Avoid `Cloneable`.

### Guideline 6-5: Don't trust identity equality on overridable objects
Use `IdentityHashMap` or package-private keys.

### Guideline 6-6: Treat passing input to untrusted object as output
Clone mutable data before sending.

### Guideline 6-7: Treat output from untrusted object as input
Copy and validate returns from untrusted objects.

### Guideline 6-8: Define wrapper methods around modifiable state
Enable validation before setting new values.

### Guideline 6-9: Make public static fields final
Public non-final statics can be trivially modified.

### Guideline 6-10: Ensure public static final values are constants
Use `List.of()`, `Set.of()`, `Map.of()` (Java 9+) for unmodifiable collections.

### Guideline 6-11: Do not expose mutable statics
Mutable statics allow interference between unrelated code.

### Guideline 6-12: Do not expose modifiable collections
Use `Collections.unmodifiable...()` or `List.of()`/`copyOf()`.

## 7 Object Construction

### Guideline 7-1: Avoid exposing constructors of sensitive classes
Use static factory methods instead.

### Guideline 7-3: Defend against partially initialized instances
Non-final classes must remain unusable until constructor completes.

### Guideline 7-4: Prevent constructors from calling overridable methods
May leak `this` reference before full initialization.

### Guideline 7-5: Defend against cloning of non-final classes
Non-final classes implementing Cloneable can be unexpectedly cloned.

## 8 Serialization and Deserialization

**Note: Deserialization of untrusted data is inherently dangerous and should be avoided.**

### Guideline 8-1: Avoid serialization for security-sensitive classes
Serializable creates public interface to all fields and hidden constructor.

### Guideline 8-2: Guard sensitive data during serialization
Use `transient` fields, `serialPersistentFields`, `writeReplace`, or `Externalizable`.

### Guideline 8-3: View deserialization as object construction
Deserialization creates instance without invoking constructor. Use `readFields()` instead of `defaultReadObject`.

### Guideline 8-4: Duplicate security checks during serialization/deserialization
Checks in constructors must be duplicated in `readObject`/`readObjectNoData`.

### Guideline 8-6: Filter untrusted serial data
Use Serialization Filtering (JDK 9+, enhanced in JDK 17 with context-specific filters). Prefer allow-lists over reject-lists.

## 9 Access Control

**Note: Security manager deprecated in Java 17, permanently disabled in Java 24.**

### Guideline 9-1: Understand permission checks
Standard check ensures each call stack frame has required permission (intersection).

### Guideline 9-2: Beware callback methods
Callbacks invoked with full permissions. Malicious code can bridge to security-checked operations.

### Guideline 9-3: Safely invoke doPrivileged
Don't use caller-provided inputs with doPrivileged. Keep privileged sections small.

### Guideline 9-4: Restrict privileges through doPrivileged
Use artificial AccessControlContext with no permissions to remove all privileges.

### Guideline 9-5: Careful caching of privileged operations
Cached results must not be passed to contexts without required permissions.

### Guideline 9-6: Transfer context
Store AccessControlContext for later use with two-argument doPrivileged.

### Guideline 9-7: Thread construction transfers context
New threads execute with context present when Thread object was constructed.

### Guideline 9-8 to 9-14: Caller-sensitive methods
Many APIs vary behavior based on immediate caller's class loader or module. Don't invoke on behalf of untrusted code.

### Guideline 9-15: Design InvocationHandlers conservatively
Validate method names to prevent misuse.

### Guideline 9-17: Isolate unrelated code
Use separate class loaders and thread groups for untrusted code from different origins.

### Guideline 9-18: Prevent unauthorized construction
Enforce SecurityManager checks at all instantiation points.

### Guideline 9-19: Defend against partially initialized instances
Use initialized flag or pimpl pattern for non-final classes.

### Guideline 9-20: Serialization permissions
Don't deserialize with permissions unsuitable for the data.

## Appendix A: JNI Security

### JNI-1: Only use JNI when necessary
Native code falls back to C/C++ security level.

### JNI-2: Be aware of C/C++ threat model
Memory exploits possible in native code. Use heap checking tools.

### JNI-3: JNI can violate Java visibility
Native code not limited by Java access controls or security policies.

### JNI-4: Secure JNI from Java side
Validate data before passing to native methods. Keep native methods private.

### JNI-5: Test JNI for concurrent access
Apply proper synchronization to avoid race conditions.

### JNI-6: Secure library loading
Don't invoke loadLibrary on behalf of untrusted code. Avoid relative RPATH.

### JNI-7: Validate at language boundary
Revalidate input on native side. Use `-Xcheck:jni`.

### JNI-8: Handle exceptions in JNI
Native code must explicitly check for Java exceptions after operations.

### JNI-9: Follow secure development practices
Enable stack cookies, ASLR, NX bit, and other OS protections.

### JNI-10: Ensure bundled JVMs meet secure baselines
Regularly update with critical patch updates.
