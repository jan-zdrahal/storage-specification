# Storage Specification

Version: 1.0  
Status: Stable  
Date: 2026-03-14  

Author: Jan Zdráhal  
ORCID: https://orcid.org/0009-0005-2012-1234  
DOI: https://doi.org/10.5281/zenodo.19011390  

---

## 1. Overview

This document defines the Storage Specification, a minimal formal model for storage systems.

The specification establishes a minimal semantic foundation and provides a formal description of:

- a storage primitive operating on opaque values
- an identifier-based storage model using records and queries
- a storage profile framework for constrained specialization

---

## 2. Scope

This specification defines:

- a minimal storage primitive with explicitly weak guarantees over opaque values  
- an identifier-based storage model with records, identifiers, and query-based retrieval  
- a profile framework for constraining behavior explicitly declared UNSPECIFIED  

This specification does **not** define:

- durability, persistence, or retention guarantees  
- ordering, completeness, or determinism of read operations  
- concurrency, transactions, or performance characteristics  
- indexing, query languages, or system architecture  

---

## 3. Conceptual Structure

The specification is organized into the following components:

### 3.1 Storage Primitive

Defines the minimal abstraction of storage.

- values are opaque and uninterpreted  
- interaction is defined by accept and read operations  
- read behavior is explicitly weak and non-deterministic  

---

### 3.2 Identifier-Based Storage Model

Defines structured storage over records.

- records are pairs of identifier multiset and payload  
- retrieval is performed via query-based identifier matching  
- eligibility is defined by intersection between identifiers and query  

---

### 3.3 Storage Profile Framework

Defines constrained extensions of the base model.

- profiles restrict behavior declared UNSPECIFIED  
- base axioms MUST NOT be weakened  
- profiles are explicitly identified and immutable  

---

## 4. Normative Status

This document is normative.

All statements in this specification are to be interpreted as normative unless explicitly stated otherwise.

---

## 5. Publication

The canonical, citable version of this specification is:

https://doi.org/10.5281/zenodo.19011390

---

## 6. Versioning

The DOI-bound publication defines the authoritative version of this specification.

Repository contents may include non-normative updates that do not modify the specification.

---

## 7. Notes

This specification intentionally defines a minimal semantic foundation.

Behavior not explicitly defined is considered UNSPECIFIED and may be constrained only through storage profiles.

This repository MUST remain consistent with the DOI-bound publication.
