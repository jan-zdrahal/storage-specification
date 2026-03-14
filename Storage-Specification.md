# Storage Specification

**Version:** 1.0  
**Status:** Stable  
**Date:** 2026-03-14  
**Author:** Jan Zdráhal  
**ORCID:** https://orcid.org/0009-0005-2012-1234  
**DOI:** https://doi.org/10.5281/zenodo.19011390  

Document License: Creative Commons Attribution-NoDerivatives 4.0 International (CC BY-ND 4.0)  
Copyright (c) 2026 Jan Zdráhal

---

## Status of This Document

This document defines the Storage Specification, a minimal formal model for storage systems.

The specification is published as Version 1.0 (Stable).

Future revisions MAY clarify text, introduce editorial improvements, or extend the specification through compatible updates.

The key words MUST, MUST NOT, SHOULD, and MAY in this document are to be interpreted as described in RFC 2119 and RFC 8174.

This specification intentionally defines a minimal semantic foundation for storage systems. Additional behavior and stronger guarantees MAY be defined through storage profiles specified under the Storage Profile Framework.

---

## 1. Storage Primitive

The Storage Primitive defines the minimal abstraction of a storage system capable of accepting opaque values and exposing stored values.

This primitive intentionally provides extremely weak guarantees in order to serve as a universal foundation for higher-level storage models.

### 1.1 Notation

Let **Value** be an uninterpreted set of opaque values.

Values are treated as atomic elements whose internal structure is outside the scope of this specification.

### 1.2 System Model

A storage implementation is modeled as a state machine with:

- internal state **Σ** (uninterpreted)
- operation **accept(v)**
- operation **read()**

where:

```
v ∈ Value
```

The operation **read()** returns a finite multiset of values.

**AcceptedValues** denotes the set of values for which the operation **accept(v)** has completed successfully.

### 1.3 Axioms

A storage system is SP-conformant if and only if axioms SP1–SP5 hold.

#### SP1 — Value Opaqueness

The implementation MUST treat values as opaque.

The implementation MUST NOT interpret, validate, normalize, or transform values supplied by the client.

#### SP2 — Accept Atomicity

The operation **accept(v)** MUST be atomic with respect to observation.

- on success: the value becomes part of internal state
- on failure: the value MUST NOT become observable

#### SP3 — Accept Result Observability

The distinction between success and failure of **accept(v)** MUST be observable by the client.

#### SP4 — Read Soundness

The operation **read()** MUST NOT return values that have never been successfully accepted.

Formally:

```
∀ x ∈ read() : x ∈ AcceptedValues
```

#### SP5 — Read Non-Determinism

The operation **read()** MAY return:

- all accepted values
- some accepted values
- none of the accepted values

Ordering of returned values is **UNSPECIFIED**.

Repeated calls to **read()** are **NOT REQUIRED** to return identical results.

### 1.4 Non-Axioms (Explicitly Unspecified)

Unless constrained by a higher-level specification, the following properties are **UNSPECIFIED**:
	
- durability
- persistence across crashes
- ordering of values
- uniqueness of values
- deduplication behavior
- retention policies
- mutation or deletion
- concurrency semantics
- performance characteristics
- security properties

### 1.5 Conformance

An implementation conforms to the Storage Primitive if it satisfies axioms **SP1–SP5**.

Clients MUST NOT rely on any behavior declared **UNSPECIFIED**.

---

## 2. Identifier-Based Storage Model

This section defines a structured storage model built on top of the Storage Primitive.

The model introduces records, identifiers, and query-based retrieval.

The Identifier-Based Storage Model is a specialization of the Storage Primitive in which Value is instantiated as Record and the read() operation is specialized into read(Q).

## 2.1 Notation

- Let **Identifier** be an uninterpreted set of opaque values.
- Let **Payload** be an uninterpreted set of opaque values.

A multiset I over Identifier is defined by a multiplicity function

```
μ_I : Identifier → ℕ
```

with finite support.

The support of a multiset I is defined as:

```
support(I) = { i ∈ Identifier | μ_I(i) > 0 }
```

A record is a pair

```
r = (I, P)
```

where:

- **I** is a finite multiset of Identifier
- **P** ∈ **Payload**

A query **Q** is a finite set of identifiers.

### 2.2 System Model

A storage implementation is modeled as a state machine with:

- internal state **Σ**
- operation **accept(r)**
- operation **read(Q)**

The operation **read(Q)** returns a finite set of records.

No further properties (ordering, durability, concurrency, indexing, retention) are assumed unless mandated by axioms.

AcceptedRecords denotes the set of records for which the operation accept(r) has completed successfully.

Two records r₁ = (I₁, P₁) and r₂ = (I₂, P₂) are equal if and only if:

```
I₁ = I₂ ∧ P₁ = P₂
```

Multiple successful accept operations with identical records do not create distinct record instances in AcceptedRecords.


### 2.3 Identifier Matching

Identifiers match if and only if they are equal.

Formally:

```
Match(i, q) ⇔ i = q
```

No other matching relation is permitted.

### 2.4 Definition: Eligibility

**E1 (Eligibility)**

A record **r = (I, P)** is eligible for a query **Q** if and only if the record contains at least one identifier that is equal to an identifier in **Q**.

Formally:

```
Eligible(r, Q) ⇔ support(I) ∩ Q ≠ ∅
```
Identifier multiplicity does not affect read eligibility unless specified by a profile.

### 2.5 Axioms

A storage system conforms to the Identifier-Based Storage Model if and only if axioms **S1–S8** hold.


#### S1 — Record Opaqueness (Identifiers)

The implementation MUST treat identifiers as opaque values.

The implementation MUST NOT interpret, validate, normalize, or transform identifiers supplied by the client.

#### S2 — Record Opaqueness (Payload)

The implementation MUST treat payload values as opaque.

The implementation MUST NOT interpret, validate, normalize, or transform payload values supplied by the client.

#### S3 — Accept Precondition — Record Well-Formedness

The operation **accept(r)** MUST fail if r is not a well-formed record.

A record **r = (I, P)** is well-formed if and only if:

- **I** is a finite multiset over **Identifier**
- **P ∈ Payload**

The multiset I MAY be empty.

Duplicate identifiers in I are permitted.

#### S4 — Accept Atomicity per Record

The operation **accept(r)** MUST be atomic with respect to record visibility.

- on success: the entire record r becomes part of the internal state
- on failure: no part of r becomes visible through **read(Q)**

#### S5 — Accept Result Observability

The distinction between success and failure of **accept(r)** MUST be observable by the client.

#### S6 — Read Empty Query

If the query **Q** is empty, the operation

```
read(∅)
```

MUST return the empty set.

#### S7 — Read Eligibility Soundness

The operation **read(Q)** MUST NOT return any record that is not both:

1.	successfully accepted previously, and
2.	eligible for the query **Q.**

Formally:

```
∀ r ∈ read(Q) :
    r ∈ AcceptedRecords ∧ Eligible(r, Q)
```
where **AcceptedRecords** denotes the set of records whose **accept(r)** operation has completed successfully.

#### S8 — Read Completeness and Ordering Unspecified

For any query **Q**, the operation **read(Q)** MAY return:
	•	all eligible records
	•	some eligible records
	•	none of the eligible records

The following properties are **UNSPECIFIED**:

- completeness of results
- ordering of returned records
- determinism of repeated reads

### 2.6 Non-Axioms (Explicitly Unspecified)

Unless constrained by a profile, the following are **UNSPECIFIED**:

- durability
- concurrency semantics
- retention
- deletion
- uniqueness of identifiers
- performance characteristics
- security properties

### 2.7 Conformance

An implementation conforms to the Identifier-Based Storage Model if it satisfies axioms **S1–S8**.

---

## 3. Storage Profile Framework

### 3.1 Scope

The Storage Profile Framework defines how storage profiles may be declared and constrained on top of the Storage Specification.

Profiles allow specialization of storage behavior without modifying the core model.

### 3.2 Relationship to the Storage Specification

Storage profiles operate on top of the Identifier-Based Storage Model.

Profiles:

- MUST conform to the Storage Specification
- MUST NOT weaken any base axiom
- MAY strengthen behavior declared **UNSPECIFIED**
- MAY introduce additional failure conditions provided they do not contradict base axioms.

Conceptually:

```
StorageInstance = (StorageSpecification, Profile, Σ)
```

### 3.3 Storage Profile Model

A storage profile defines additional constraints or behaviors layered on the base model.

Profiles may define:

- identifier structure
- read semantics
- record lifecycle constraints
- durability guarantees
- mutation or immutability rules
- indexing rules
- additional retrieval mechanisms
- serialization rules
- integrity or verification mechanisms

### 3.4 Profile Descriptor

Every profile MUST define a **Profile Descriptor** containing at least:

- ProfileID
- BaseSpecification
- Version
- Status

Profiles are immutable once published.

### 3.5 Permitted Profile Constraints

Profiles MAY constrain behavior declared **UNSPECIFIED**, including:

- identifier cardinality
- identifier uniqueness
- constrained read behavior
- result completeness guarantees
- lifecycle constraints
- indexing mechanisms
- additional retrieval operations

### 3.6 Forbidden Profile Modifications

Profiles MUST NOT:

- redefine **accept**
- redefine **read**
- alter identifier matching semantics
- alter the eligibility predicate
- weaken base axioms

### 3.7 Profile Identification

Each profile MUST define a unique **ProfileID**.

Profile identifiers SHOULD be globally unique.

### 3.8 Profile Conformance

Implementations may claim conformance at two levels:

**Base Conformance**

Implementation satisfies the Storage Specification.

**Profile Conformance**

Implementation satisfies:

```
Storage Specification + Profile
```

---

## 4. Relation to Existing Storage Models

This section is informational and does not define normative requirements.

The Storage Specification intentionally defines a **minimal semantic foundation** for storage systems.  
Many widely used storage models introduce additional structure or behavioral guarantees that are outside the scope of the base model defined here.

Examples of such systems include:

- key–value stores
- relational databases
- object stores
- message queues
- content-addressable storage systems

These systems typically impose additional constraints such as:

- structured identifiers or schemas
- deterministic read semantics
- stronger guarantees on visibility or ordering
- transactional or concurrency semantics
- lifecycle or retention policies
- indexing and query mechanisms
- replication or distribution strategies

Within the framework defined by this specification, such additional constraints can be expressed through **storage profiles** that restrict or extend behaviors intentionally left **UNSPECIFIED** in the core model.

The Storage Specification therefore serves as a minimal abstraction layer capable of describing a broad class of storage systems without committing to any particular data model, query semantics, or operational guarantees.


### 4.1 Example: Key–Value Storage Profile (Informational)

This subsection illustrates how a commonly used storage model can be expressed within the framework
defined by this specification.

A key–value storage system can be represented as a constrained form of the Identifier-Based Storage Model.

In such a system, each stored value is associated with exactly one identifier (the key), and
retrieval is performed using that identifier.

Within the model defined by this specification, a key–value storage profile can be described using
the following constraints.

#### Identifier Constraint

Each record MUST contain exactly one identifier.

```
∀ r = (I, P) :
|support(I)| = 1
```

#### Query Constraint

Queries MUST contain exactly one identifier.

```
∀ Q :
|Q| = 1
```

#### Operational Interpretation

Under these constraints, the storage operations can be interpreted as:

```
put(k, v)  := accept(({k}, v))
get(k)     := read({k})
```

The resulting behavior corresponds to the common key–value storage abstraction.

Many key–value storage systems provide additional guarantees beyond those required by the base model, such as deterministic lookup behavior or stronger visibility guarantees. Such properties are outside the scope of this specification and may be defined by specific storage profiles.

---

## 5. Conformance Claims

An implementation claiming conformance to the Storage Specification
MUST satisfy all normative axioms defined in Sections 1–3.

Conformance claims MUST identify the version of the Storage
Specification to which the implementation conforms.

If storage profiles are implemented, the conformance claim
MUST explicitly identify each applied profile.

Implementations that satisfy only a subset of the specification
MUST NOT claim full conformance.

---

END OF Storage Specification
