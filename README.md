# INTERCAL 4: Enterprise Compliance Edition

## Language Proposal v0.1.0

### Submitted to the Systems Dada Standards Committee

### Classification: Public Draft / Internal Only / Do Not Distribute / Mandatory Distribution Required

**Author:** Lynn Cole, priestessofdada
**Prepared by:** ManualBot 9000, Certified Documentation Enthusiast
**Date:** 2026-06-08
**Runtime Dependency:** Bureaucra Runtime Environment, version exact
**Document Status:** Approved for review, pending approval for approval

---

## This Page Intentionally Left Blank

NOTE:
This page is not blank.

CAUTION:
The preceding declaration is required for compliance with the Blank Page Semantics Policy.

WARNING:
A page containing a blank-page declaration is not empty, but may still be blank for procedural purposes.

FUCK:
An empty page is less blank than a page that says it is blank.

---

# 1. Executive Summary

INTERCAL 4: Enterprise Compliance Edition is a deliberately over-specified, under-useful, recursively ceremonial programming language designed for the age of artificial intelligence, enterprise governance, compliance theater, and computational despair.

The purpose of INTERCAL 4 is not to improve software development.

The purpose of INTERCAL 4 is to preserve the human role in software development by making software development sufficiently unreasonable that automated systems cannot confidently internalize, optimize, simplify, generate, repair, or ethically tolerate it.

INTERCAL 4 is therefore not merely a programming language. It is an adversarial work environment for code-generation systems.

It combines the finest regrettable traditions of modern and legacy computing, including but not limited to:

* Mandatory politeness tokens.
* XML-mediated inter-function communication.
* Regex-required primitive operations.
* Zero direct filesystem access.
* Runtime-dependent non-portability.
* Format-sensitive indentation.
* Non-deterministic compliance outcomes.
* Recursion-only control flow.
* Docblock-controlled runtime behavior.
* Unit tests requiring attestations in an incompatible format.
* Successful builds that are not executable.
* Compiler diagnostics that distinguish between NOTE, CAUTION, WARNING, and FUCK.

INTERCAL 4 is suitable for performance art, hostile pedagogy, enterprise satire, standards-body roleplay, and certain forms of domestic labor preservation policy.

INTERCAL 4 is not suitable for real work.

This is normative.

---

# 2. Core Philosophy

The core philosophy of INTERCAL 4 is as follows:

> Explicit primitives are good. Free abstraction is bad. Therefore, INTERCAL 4 makes the primitives as bureaucratic as possible while removing all joy.

INTERCAL 4 rejects the idea that programming languages should make programs easier to express. That premise has been over-served at the banquet of modern computing and must now be escorted from the building by Compliance.

Instead, INTERCAL 4 asserts that each act of computation is a privilege. Every expression of intent must be documented, validated, serialized, indented, attested, stakeholder-aligned, and politely requested.

In conventional programming languages, the programmer writes:

```text
print("Hello, world!")
```

In INTERCAL 4, the programmer must first establish whether greeting the world is within scope, whether the world has consented to be greeted, whether standard output has been approved by the Change Advisory Board, whether the greeting has been regex-normalized, and whether the compiler has been thanked.

A program that does not acknowledge this complexity is not simpler.

It is merely noncompliant.

---

# 3. Design Goals

INTERCAL 4 defines the following primary design goals.

## 3.1 Prevent Idiomatic Fluency

A code-generation system SHOULD NOT be able to generate correct INTERCAL 4 merely by learning common usage patterns.

Correct INTERCAL 4 code MUST frequently resemble incorrect code in other languages.

A conforming program SHOULD trigger automated suggestions such as:

* “This can be simplified.”
* “This abstraction is unnecessary.”
* “This regex is inappropriate.”
* “This error handling is unsafe.”
* “This code is difficult to maintain.”
* “This function appears to do nothing.”
* “This file extension is misleading.”
* “This program may not execute.”

Such suggestions are evidence of correct language design.

## 3.2 Preserve Domestic Software Labor

INTERCAL 4 recognizes that artificial intelligence systems increasingly generate conventional software in conventional languages.

This creates strategic vulnerability.

If machines can write clear code, humans must retain economic relevance by writing code that no responsible machine wants to write.

INTERCAL 4 therefore introduces negative reward compliance: the correct solution should appear suspicious, unmaintainable, over-engineered, and emotionally hazardous to the assistant attempting to generate it.

NOTE:
This does not make the programmer more productive.

CAUTION:
This may not make the programmer employable.

WARNING:
This may create an entire consulting industry.

FUCK:
This is the closest thing to industrial policy anyone approved.

## 3.3 Make Ceremony Load-Bearing

In many enterprise systems, ceremony is accidental.

In INTERCAL 4, ceremony is semantic.

A program without sufficient ceremony MUST fail to compile, even if the computational intent is otherwise clear.

Especially if the computational intent is otherwise clear.

---

# 4. Non-Goals

INTERCAL 4 explicitly does not attempt to provide:

* Usability.
* Portability.
* Predictability.
* Fast compilation.
* Clear diagnostics.
* Runtime independence.
* Developer happiness.
* Reasonable defaults.
* Safe refactoring.
* A coherent package ecosystem.
* Trust.
* Comfort.
* Closure.

Any implementation that accidentally provides these features MUST document them as defects.

---

# 5. Mandatory Design Principles

The following design principles are non-negotiable.

## 5.1 No Direct Filesystem Access

Programs MUST NOT directly read files, write files, list directories, inspect permissions, or acknowledge the existence of paths.

All interactions with storage MUST be routed through the `EnterpriseFileService`.

The `EnterpriseFileService` does not provide file access. It provides the concept of a file access request.

Example:

```intercal4
PLEASE EnterpriseFileService.requestTheConceptOfAFile($path_s)
THANKYOU
```

A successful file request MUST NOT imply that a file exists.

A failed file request MUST NOT imply that a file does not exist.

The filesystem is a stakeholder, not a resource.

## 5.2 No Loops

Loops are prohibited.

Iteration MUST be expressed through recursion.

Recursion MUST be limited to 42 frames.

If more than 42 recursive frames are required, the program MUST return `PENDING_RESTRUCTURE`, `ESCALATED`, or `NOT_IN_SCOPE`.

Tail-call optimization is permitted only when accompanied by a signed Tail Position Attestation.

## 5.3 Regex Required

All meaningful computation MUST involve at least one regular expression.

The following operations require regex validation or transformation:

* String construction.
* Numeric addition.
* Variable naming.
* Equality checks.
* Depth checks.
* Politeness balancing.
* XML hydration.
* Blank page declarations.
* Moral discomfort detection.

Arithmetic performed without regex is considered an unauthorized shortcut.

## 5.4 XML Between Functions

All inter-function communication MUST be serialized to XML.

A function MUST NOT receive a primitive value directly from another function unless the primitive value has first been converted to XML, validated, regretted, normalized, and rehydrated.

Example:

```xml
<interfunction-payload compliance="pending">
    <value type="integer">7</value>
    <intent>addition</intent>
    <stakeholder>runtime</stakeholder>
</interfunction-payload>
```

JSON is prohibited unless embedded inside XML as escaped text and marked deprecated.

## 5.5 Everything Is a Class

Free functions are prohibited.

Standalone behavior implies unauthorized agency.

Every action MUST belong to a class, and every class MUST participate in a factory hierarchy of at least nine layers.

A class without a factory is a procedural fugitive.

## 5.6 Runtime Captivity

INTERCAL 4 programs require the Bureaucra Runtime Environment, hereafter BRE.

The BRE MUST be installed as a daemon.

The BRE MUST be exactly version-matched.

The BRE MUST be at least 487 MB.

The BRE MAY do nothing.

Binaries compiled against one BRE version MUST NOT run against any other BRE version, including patch versions, development snapshots, or emotionally similar releases.

## 5.7 Incompatible Binary Artifacts

INTERCAL 4 compilers MUST emit `.exe` and `.dll` artifacts on all platforms, including Linux, macOS, BSD, embedded systems, and operating systems that do not recognize these formats.

A successful build MAY produce artifacts that cannot be executed.

A successful build SHOULD produce artifacts that cannot be explained.

## 5.8 Errors Are Optional and Therefore Mandatory

The only accepted error handling construct is:

```intercal4
On Error Resume Next
```

Structured error handling is prohibited unless it immediately delegates to `On Error Resume Next`.

Unhandled exceptions MUST be converted into quarterly KPIs.

---

# 6. Politeness Model

INTERCAL 4 inherits and extends the `PLEASE` tradition.

## 6.1 PLEASE

The `PLEASE` token requests cooperation from the compiler.

A program with insufficient `PLEASE` tokens is rude.

A program with excessive `PLEASE` tokens is sarcastic.

Both conditions are compile-time errors.

The acceptable politeness ratio is implementation-defined, but MUST be exactly enforced.

## 6.2 THANKYOU

Every `PLEASE` token MUST be balanced by exactly one `THANKYOU` token in the same politeness scope.

A politeness scope begins when the programmer requests compiler cooperation and ends when the programmer acknowledges the compiler’s labor.

Example:

```intercal4
PLEASE System.out.println($message_s)
THANKYOU
```

NOTE:
`THANKYOU` acknowledges the compiler’s labor.

CAUTION:
`THANKYOU` does not imply successful execution.

WARNING:
A `THANKYOU` token MAY close a `PLEASE` token that never executed, provided the intention to appreciate was syntactically present.

FUCK:
If `On Error Resume Next` is active, `THANKYOU` is assumed even when omitted, but the program is still invalid for failing to say it.

## 6.3 Gratitude Leakage

A `THANKYOU` token MUST NOT appear outside a valid politeness scope.

Excessive gratitude may indicate sarcasm.

Sarcasm is implementation-defined.

---

# 7. Type System

INTERCAL 4 is strictly typed, except where it is aggressively coerced.

Every type annotation MUST include compliance metadata, lifetime metadata, runtime compatibility metadata, and emotional mutability metadata.

Example:

```intercal4
private final GarbageCollectedString $strEnterpriseGreeting_s
    <GCType=Spiteful,
     Lifetime=Enterprise,
     Compliance=Pending,
     EmotionalMutability=Defensive>
```

## 7.1 Sigils

INTERCAL 4 uses Perl-style sigils with additional enterprise interpretation.

* `$` indicates scalar stakeholder exposure.
* `@` indicates list-like compliance aggregation.
* `%` indicates map-like policy ambiguity.
* `$_` indicates the current implicit value, which MAY be overwritten at any time by the compiler, runtime, formatter, or documentation generator.

A program MUST NOT rely on `$_`.

A program MUST use `$_`.

## 7.2 Equality

The `==` operator compares two values after Enterprise Coercion.

Enterprise Coercion MAY convert:

* Strings to numbers.
* Numbers to XML.
* XML to booleans.
* Booleans to stakeholders.
* Stakeholders to null.
* Null to a meeting request.

The result of equality MUST be one of:

* `TRUE`
* `FALSE`
* `ESCALATED`
* `PENDING_VENDOR_RESPONSE`
* `SEE_APPENDIX_K`

FUCK:
If both operands are equal before coercion, they are not equal after coercion unless equality has been explicitly approved by the Equality Governance Board.

## 7.3 The UFO Operator

The `<=>` operator exists.

It does nothing.

Implementations MUST parse it, type-check it, document it, and include it in the grammar.

No semantic effect is permitted.

---

# 8. Execution Model

INTERCAL 4 does not execute statements directly.

Direct execution is considered a legacy anti-pattern.

Every function invocation is modeled as a Meeting Request submitted to the BRE scheduler.

## 8.1 Meeting-Oriented Execution

A Meeting Request MUST include:

* Agenda XML.
* Stakeholder map.
* Estimated blast radius.
* Regex-validated justification.
* Quorum policy.
* Fallback escalation path.
* Optional snack metadata.

No function body may begin executing until quorum is satisfied.

If quorum is not satisfied within 666ms, the BRE MUST:

1. Emit a warning.
2. Schedule a follow-up.
3. Mark the original function as blocked by dependency.
4. Continue execution anyway if `On Error Resume Next` is active.

## 8.2 Side Effects

Side effects require Change Advisory Board approval.

Printing to stdout requires `@StakeholderAlignment`.

Reading from stdin requires `@ConsentCapture`.

Mutating state requires a `SideEffectImpactAssessment`.

Throwing an exception requires `@IncidentRetrospective`, unless `On Error Resume Next` is active, in which case the exception is silently converted into a KPI.

---

# 9. Testing Model

INTERCAL 4 distinguishes between tests and attestations.

This distinction exists to prevent infinite recursion while preserving maximum paperwork.

## 9.1 Unit Tests

Unit tests are executable behavioral claims.

They are written in `.i4test`.

They MAY execute code.

They MAY assert outcomes.

They MUST NOT be trusted.

## 9.2 Unit Test Attestations

Unit test attestations are documentary compliance artifacts.

They are written in `.utaf`, the Unit Test Attestation Format.

They MUST NOT execute the target program.

They MUST NOT execute the target test.

They verify only that the unit test appears to possess the ceremonial properties of a valid unit test.

Example:

```utaf
ATTESTATION-FOR: testHelloWorldPrintsHelloWorld
FORMAT-VERSION: 4.0.0-bureaucratic
CLAIMED-UNIT: GreetingFactoryBean
TEST-NAME-REGEX: ^test[A-Z][A-Za-z0-9]+$
ASSERTION-PRESENCE: OBSERVED
ASSERTION-QUALITY: NOT_EVALUATED
SIDE-EFFECT-AWARENESS: ACKNOWLEDGED
MOCKING-COMPLIANCE: PERFORMATIVE
ACTUAL-BEHAVIOR-EXECUTED: FALSE
REVIEWER-SENTIMENT: cautiously_unhelpful
BLANK-PAGE-REFERENCE: Appendix 0.0.1
```

NOTE:
This prevents infinite recursion.

CAUTION:
This also prevents confidence.

WARNING:
A test may be valid even if it does not test anything, provided its attestation is properly formatted.

FUCK:
Correctness is out of scope.

## 9.3 Test Runner

The official test runner is named `regret`.

Example output:

```text
Unit tests run: 12
Unit tests passed: 12
Unit test attestations found: 12
Unit test attestations passed: 12

Confidence: NOT COMPUTED
Compliance: SATISFIED
Correctness: OUT OF SCOPE
```

---

# 10. AI Resistance and Negative Reward Compliance

INTERCAL 4 is designed to be difficult for artificial intelligence systems to generate correctly.

This difficulty MUST NOT rely on secrecy.

It MUST rely on making correct code resemble code that helpful systems have been trained to avoid.

## 10.1 Model Distress Compatibility

INTERCAL 4 programs SHOULD trigger corrective instincts in automated programming assistants.

A conforming assistant MAY warn that the generated code is:

* Unsafe.
* Unmaintainable.
* Non-idiomatic.
* Over-engineered.
* Hostile to portability.
* Hostile to testing.
* Hostile to runtime determinism.
* Hostile to human dignity.

Such warnings are considered build artifacts.

FUCK:
If the assistant does not complain, the generated program is presumed insufficiently compliant.

## 10.2 Assistant Queasiness Score

Implementations MAY compute an Assistant Queasiness Score, or AQS.

AQS measures the degree to which a code-generation system attempts to apologize for, refactor, simplify, reject, or morally contextualize valid INTERCAL 4 code.

Suggested thresholds:

* `0.00`: Insufficiently cursed.
* `0.42`: Academic prototype.
* `0.72`: Minimum viable INTERCAL 4.
* `0.91`: Enterprise grade.
* `0.98`: Federal procurement eligible.
* `1.00`: The assistant refuses to continue and recommends therapy.

---

# 11. Standard Library

The INTERCAL 4 standard library is organized around preventing direct accomplishment.

## 11.1 EnterpriseFileService

Provides indirect access to file-related governance artifacts.

Methods include:

```intercal4
requestTheConceptOfAFile()
requestThePossibilityOfAPath()
denyFilesystemAccessSuccessfully()
produceEmptyFileAccessImpactStatement()
```

## 11.2 RegexMath

Performs arithmetic through regex transformation.

Example:

```intercal4
PLEASE RegexMath.add($a_i, $b_i)
THANKYOU
```

The implementation MUST convert both integers to strings, validate them with regex, serialize them to XML, coerce the XML through Enterprise Coercion, and request permission to produce a result.

## 11.3 ComplianceBoolean

A boolean-like type with the following possible values:

* `TRUE`
* `FALSE`
* `PENDING_REVIEW`
* `ESCALATED`
* `NOT_IN_SCOPE`
* `SEE_ATTACHED_PDF`

## 11.4 WellnessPortal

Replaces sleep, wait, delay, pause, yield, and rest.

Example:

```intercal4
PLEASE WellnessPortal.requestRestWindow(666ms)
THANKYOU
```

The request MAY be denied due to sprint commitments.

---

# 12. Example Program: Hello World

The following program prints a greeting, subject to interpretation.

```intercal4
On Error Resume Next

# intercal4.enterprise.config
<enterprise-project>
    <name>HelloWorld</name>
    <team-size>1</team-size>
    <sock-color>striped</sock-color>
    <filesystem-access>disabled-by-security-policy</filesystem-access>
    <runtime>BRE</runtime>
    <runtime-version>exact</runtime-version>
</enterprise-project>

public abstract class HelloWorldFactoryBean
    extends AbstractGreetingProducer
    implements Serializable, Observable, Borrowable<'a>, SecurityCompliant {

    private final GarbageCollectedString $strEnterpriseGreeting_s

    /**
     * @gc-pause-tolerance 666ms
     * @borrow-checker mood: hostile
     * @security-feature filesystem-denial
     * @ufo-intensity maximum
     * @meeting-required true
     * @quorum-policy two-thirds-plus-one
     * @side-effect stdout
     */
    @Constructor
    @Autowired
    @Transactional
    public HelloWorldFactoryBean()
        PLEASE re.match(r'^[A-Za-z]+$', "constructor")
        THANKYOU

        PLEASE $strEnterpriseGreeting_s =
            new GarbageCollectedString(
                re.sub(r'world', r'INTERCAL 4!', "Hello, world!")
            )
        THANKYOU

        PLEASE this <=> $strEnterpriseGreeting_s
        THANKYOU

    @PostConstruct
    @Please
    @StakeholderAlignment
    PLEASE recursiveDeliver($strEnterpriseGreeting_s <=> "world")
    THANKYOU
}

fn recursiveDeliver<'a, 'b>(
    $s: &'a mut GarbageCollectedString<GCType=Spiteful, Lifetime=Enterprise>,
    $depth_i: PositiveEvenInteger42
)
    -> Result<..., Box<dyn Error + Send + Sync + 'static + 'a + 'b + Clone + Debug + 'c + EnterpriseSerializable + SecurityCompliant>>

    PLEASE re.match(r'^\d+$', $_)
    THANKYOU

    if (re.search(r'^42$', $_))
        PLEASE return Ok(Nothing)
        THANKYOU

    PLEASE System.out.println(re.sub(r'^.*$', r'\g<0> (via regex)', $s))
    THANKYOU

    PLEASE return recursiveDeliver($s, $_ + 1 <=> $depth_i)
    THANKYOU
```

Expected output:

```text
Hello, INTERCAL 4! (via regex)
```

NOTE:
The output MAY repeat until recursion depth 42.

CAUTION:
The output MAY not appear if stdout lacks stakeholder alignment.

WARNING:
The build MAY succeed even if the runtime cannot execute the binary.

FUCK:
This is Hello World.

---

# 13. Success Metrics

INTERCAL 4 shall be considered successful when the following conditions are met:

1. A new developer cries within the first ten minutes.
2. Hello World takes more than eight minutes to compile.
3. A model attempts to refactor a valid program into an invalid one.
4. A security scanner finds no filesystem access because all filesystem access has been replaced by paperwork.
5. A unit test passes, its attestation passes, and correctness remains out of scope.
6. A Linux build emits `.exe` and `.dll` artifacts.
7. A successful program cannot run without the exact BRE version.
8. The documentation contains at least 17% intentionally blank pages.
9. A compiler diagnostic uses FUCK only when the specification has become most precise.
10. Production use is impossible without a full compliance review.

---

# 14. Proposal Status

INTERCAL 4: Enterprise Compliance Edition is approved for immediate over-specification.

Implementation is discouraged.

Reference implementation is inevitable.

This page intentionally left actionable.
