# Storage Specification

Version: 1.0  
Status: Stable  
Date: 2026-03-14  

Author: Jan Zdráhal  
ORCID: https://orcid.org/0009-0005-2012-1234  
DOI: https://doi.org/10.5281/zenodo.19011390  

---

## 1. Overview

This document provides a structured overview of the Storage Specification and its conceptual components.

---

## 2. Scope

This specification defines:

- a minimal storage primitive operating on opaque values  
- an identifier-based storage model using records and query-based retrieval  
- a storage profile framework for constraining behavior declared **UNSPECIFIED**  

This specification does not define:

- durability, persistence, or retention guarantees  
- ordering, completeness, or determinism of read operations  
- concurrency, transactions, or performance characteristics  
- indexing, query languages, or system architecture  

---

## 3. Conceptual Structure

The specification is organized into the following components:

### 3.1 Storage Primitive

Defines the minimal abstraction of storage.

- opaque values  
- accept and read operations  
- weak, non-deterministic read behavior  

---

### 3.2 Identifier-Based Storage Model

Defines structured storage over records.

- records as (identifier multiset, payload)  
- query-based retrieval  
- eligibility defined by identifier intersection  

---

### 3.3 Storage Profile Framework

Defines constrained extensions of the base model.

- constrains behavior declared **UNSPECIFIED**  
- MUST NOT weaken base axioms  
- explicitly identified profiles  

---

## 4. Publication

The canonical, citable version of this specification is:

https://doi.org/10.5281/zenodo.19011390  

---

## 5. Versioning

The DOI-bound publication defines the authoritative version of this specification.

The repository content must not contradict the DOI-bound publication.

---

## 6. Related Specifications

N/A

---

## 7. License

This specification is licensed under:

CC BY-ND 4.0
