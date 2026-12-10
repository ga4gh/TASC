# GA4GH 2026 TASC Interoperability

**Document Type**: Directive  
**Recommendation**: GA4GH-REC-07  
**Source**: TASC  
**Title**: GA4GH 2026 TASC Interoperability  
**Description**: Defines interoperability for GA4GH technical products across syntactic, semantic and behavioral layers, sets out how TASC assesses interoperability risk in PDAP v3.0, and describes how existing products come into alignment.  
**Related GitHub issues**: [#91](https://github.com/ga4gh/TASC/issues/91)  
**Raised by**: Alex Wagner, Mónica Muñoz Torres  
**Authors**: Alex Wagner, Mónica Muñoz Torres  
**Version**: 1.0.0  
**Date:** 2026-12-03  
**Status:** Draft  
**Keywords**: interoperability, pdap, risk-tier, syntactic, semantic, behavioral, alignment  
**Work Streams Impacted**: All Work Streams  
**Products Affected**: All GA4GH Technical Products

## Table of contents

- [1. The GA4GH Interoperability Mandate](#1-the-ga4gh-interoperability-mandate)
- [2. Interoperability Framework Goal](#2-interoperability-framework-goal)
- [3. Development Paths](#3-development-paths)
- [References](#references)
- [Related ADRs](#related-adrs)

## 1. The GA4GH Interoperability Mandate

In 2020, the GA4GH Gap Analysis report [GAP-ANALYSIS] stated that effectively driving uptake of GA4GH standards depended upon the development of “an interconnected suite of standards that are compatible and interoperable with each other and hardened for real-world use.” [ROADMAP]

The report gave TASC a role in this work: technical recommendations that affect multiple Work Streams, such as best practices for namespacing, GitHub usage, and common data elements, made at the request of Work Streams or on TASC’s own initiative [ROADMAP]. It also identified the need for a cross-Work Stream solution to document GA4GH object standards, common data formats, and semantics [ROADMAP]. This framework takes up part of that need: **its semantic layer requires products to reuse or explicitly map shared definitions instead of redefining them**.

TASC developed this framework in response to that mandate. It defines interoperability for GA4GH technical products, sets out how TASC assesses interoperability risk as products move through PDAP v3.0 [PDAP], and describes how existing products come into alignment.

The key words MUST, MUST NOT, SHOULD, SHOULD NOT, and MAY in this document are to be interpreted as described in BCP 14 (RFC 2119 and RFC 8174) when, and only when, they appear in all capitals.

## 2. Interoperability Framework Goal

The goal of this framework is coordinated, aligned design across GA4GH products that minimizes cross-product overhead. TASC developed it as a collaborative, cross-Work Stream effort, designed for the governance of a diverse community of volunteer-led product development teams.

### 2.1 Definition

**Interoperability** is the ability of two or more autonomous systems, applications, or components to securely, reliably, and efficiently **exchange data** and subsequently **utilize that information** without requiring custom, ad hoc integrations.

Interoperability goes beyond data exchange. It operates across three layers, described in Section 2.2.

### 2.2 The Three Layers of Interoperability

- **Syntactic Interoperability (Format):** The data is packaged and transferred using common formats and protocols (e.g., JSON over HTTP REST, described by OpenAPI, with established genomic formats such as BAM, CRAM, VCF, or plain-text sequence where a specification returns data directly). If *System A* sends a payload, *System B* can parse the structure successfully.
- **Semantic Interoperability (Meaning):** This is the most critical hurdle. Both systems share a common information model, so they interpret the data identically. If *System A* sends a timestamp or a specific status ID, *System B*’s business logic understands exactly what that data represents without ambiguity.
- **Behavioral/Pragmatic Interoperability (Workflow):** The systems align on execution state and business rules. The exchange triggers the expected, predictable workflow behavior across system boundaries, respecting concurrency, transaction boundaries, and error-handling states.

### 2.3 Interoperability of Technical Specifications

Interoperability is implemented through specific technical artifacts. TASC categorizes interoperability requirements based on the type of Technical Specification being developed, as defined in the GA4GH Product Taxonomy [TAXONOMY]. Different product types carry different weight across the syntactic, semantic, and behavioral layers (Section 2.2). Product teams MUST address the interoperability layers applicable to their product type as outlined below:

#### APIs

- **Example Products:** Data Repository Service (DRS), Workflow Execution Service (WES), Beacon, htsget.
- **Interoperability Profile:**
  - **Syntactic:** Request and response messages use JSON over HTTP, defined in a machine-readable interface description (OpenAPI), so a generic client can parse the responses of any conformant server. Data returned directly, such as sequence, alignment, or variant files, uses an established file format and a declared media type.
  - **Semantic:** Each parameter, path, and response field has one documented meaning across implementations. Where a field carries a concept another GA4GH product already defines, such as a genomic coordinate, identifier, or ontology term, the API uses that definition instead of a local one.
  - **Behavioral:** The specification defines the behavior clients depend on: resource and task states and their allowed transitions, pagination, error responses, and service discovery through Service Info. Two conformant servers given the same request return equivalent semantics results and fail in the same way.

#### Data Models, Dictionaries, and Ontologies

- **Example Products:** Variation Representation Specification (VRS), Variant Annotation Specification (VA-Spec), Phenopackets, Data Use Ontology (DUO).
- **Interoperability Profile:**
  - **Syntactic:** The model is published as a machine-readable schema (e.g., JSON Schema, Protobuf, or OWL) at a persistent URL for each released version, so any implementation can validate an instance against it.
  - **Semantic:** Each class, property, and term has one precise definition. Concepts already defined by another GA4GH product or a community ontology are reused or explicitly mapped, not redefined.
  - **Behavioral:** The specification defines the rules that turn a valid instance into a consistent result, such as validation, normalization, and identity. Independent implementations produce the same validation result and the same identity for the same instance (e.g., VRS computed identifiers).

#### Protocols

- **Example Products:** GA4GH AAI OpenID Connect Profile, GA4GH Passports.
- **Interoperability Profile:**
  - **Syntactic:** Messages and credentials use established, signed formats with a defined structure (e.g., JSON Web Tokens issued through OpenID Connect), so any compliant party can parse and verify them.
  - **Semantic:** Each claim, scope, or assertion has one defined meaning, so a credential means the same thing to every party that reads it, regardless of who issued it.
  - **Behavioral:** The specification defines the sequence of exchanges and the outcome at each step, including issuance, validation, expiration, and revocation. Independent parties following the protocol reach the same decision for the same inputs.

#### File Formats

- **Example Products:** VCF, SAM/BAM, CRAM, Crypt4GH, BED.
- **Interoperability Profile:**
  - **Syntactic:** The specification fixes the byte-level layout, encoding, header structure, and compression, so any compliant reader can parse any compliant file.
  - **Semantic:** The specification defines header metadata, fields, and coordinate conventions, distinct from user-defined fields; each has one defined meaning, so a record carries the same meaning in every tool that reads it.
  - **Behavioral:** The specification defines how tools access a file beyond a full read, such as indexing and random access by genomic region (e.g., .bai and .crai for alignments, .tbi and .csi for VCF), and how readers handle files written under earlier versions.

### 2.4 Interoperability of Resources

The GA4GH Product Taxonomy [TAXONOMY] defines Resources as guides and technical toolkits that help researchers and developers adopt GA4GH standards, and places them outside product review. TASC does not review resources as products. This section therefore gives guidance for technical toolkits that technical specifications depend on, and for guides that describe how specifications are used together.

#### Technical Toolkits

TASC assesses the interoperability of specifications, not of software. Implementations provide the evidence that a specification’s interoperability claims hold in practice, through three existing TASC outputs. Products are already required to provide a Starter Kit [TASC-ADR-008], which lowers the cost of building independent implementations, and a conformance suite traceable to their specification [TASC-ADR-009], which verifies conformance to the syntactic, semantic, and behavioral requirements above. Products advance through the maturity model on evidence from independent implementations, at least one of them open, as set out in [GA4GH-REC-04]. Where a product embeds, references, or consumes another GA4GH product, its conformance suite SHOULD include tests that exercise that dependency against the other product’s specification (e.g., VRS objects embedded in VA-Spec instances, or refget accessions used as sequence references in VRS).

#### Technical Implementation Guides

A technical implementation guide is a Guide, in the taxonomy’s terms, that describes how to use one or more GA4GH technical specifications together for a defined use case. A guide does not define new formats, interfaces, or data models. Its interoperability depends on staying within the specifications it uses. A technical implementation guide SHOULD meet the following requirements:

- It names the exact version of each specification it uses.
- It constrains the specifications it uses and does not redefine or contradict them. Data that conforms to the guide also conforms to each specification it uses.
- It expresses its constraints, such as required fields, cardinality, and value sets, in machine-readable form where the underlying specification supports it, and provides example instances that validate against both the guide and the specifications it uses.
- Where it combines specifications, it states how objects in one connect to objects in another, including the identifiers that link them.
- Where it finds a gap in a specification, it raises the gap with that specification’s product team instead of filling it with a local definition.

## 3. Development Paths

This framework sets interoperability policy for three product development paths:

1. **New products: interoperability risk assessment and evaluation through PDAP v3.0.** New products and major releases of existing products that are entering PDAP v3.0. Interoperability under this development path is forward-looking.
2. **Existing active products: interoperability alignment and gap closure.** Products under active development that are not maintained under PDAP v3.0 SHOULD follow an alignment plan that brings them under PDAP v3.0 governance. Minor and patch releases of any existing product, including products approved under PDAP v3.0, also follow this path; a major release follows path 1.
3. **Existing inactive products: documenting interoperability gaps.** Products not maintained under PDAP v3.0 that are no longer under active development undergo an audit to determine what gaps exist with other GA4GH products, which informs whether active work under path 2 is needed. This is an internal operational process and does not require active participation from TASC.

For an existing product that did not go through PDAP v3.0, its Work Stream Lead decides whether and when it enters path 2 or path 3, weighing the product’s trajectory, community demand, and continued fit.

GA4GH MUST state, for each product, the version of the PDAP under which it was approved, so that implementers can see which requirements applied to it.

### 3.1 New Products and Major Releases

New products and major releases of existing products are assessed for interoperability risk as they move through PDAP v3.0. TASC’s role at each PDAP stage is defined in the Role of TASC in the PDAP directive [GA4GH-REC-06]. This section defines how interoperability risk is assessed and managed.

#### Triage

At the PDAP v3.0 triage stage, TASC reviews the domains and data types a product will represent or exchange (for example, whether it represents patient cohorts or variants) to identify potential overlap with existing GA4GH and external products, and assigns an interoperability risk tier (see Interoperability Risk Tiers, below). The assessment is a TASC activity performed by the whole group, limited in scope to identifying which products might overlap and at what risk tier. TASC decides the tier by consensus of its reviewers. Triage proceeds as follows:

1. Each Work Stream representative on TASC identifies potential conflicts between the submitted Dossier and products in their Work Stream, and records them before the TASC discussion meeting.
2. Conflicts are raised as issues on a private TASC GitHub repository (e.g., the private TASC-PDAP-review repo), with issues for each Work Stream and for the Leadership group. An issue’s owner applies a “Review complete” label when their review is done.
3. TASC discusses the issues at a TASC meeting held at least two weeks after submission, then delivers a single aggregated response to the product team. The response comes from TASC as a group and is posted by a TASC machine user on GitHub [TASC-ADR-011].
4. Where the Dossier gives insufficient information to judge overlap, TASC assigns Tier 2 by default.

Product development MAY continue during triage at the product team’s own risk. A tier is a working assessment, not a verdict, and TASC reassesses it at each checkpoint.

#### Mitigation

For Tier 2 and Tier 3 products, representatives of the product and of the potentially overlapping products, with their Work Stream Leads, take part in developing the mitigation strategy. The product team leads this work: it consults the flagged products about where collisions exist and proposes how to address them. TASC is the escalation path when the parties cannot agree. PDAP v3.0 includes regular touchpoints for Tier 2 and Tier 3 products to identify specific features that overlap in scope and need alignment.

TASC does not prescribe the form a mitigation takes. It judges whether the mitigation sufficiently resolves the concern. Anticipated outcomes include:

- **Scope adjustment:** one product drops or narrows a feature that another product covers.
- **Common element adoption:** the products adopt the same foundational representation for the shared concept.
- **Compatibility commitment:** one product commits to native compatibility with another product’s representation or output.
- **Justified divergence:** one product diverges from another, with a justification that TASC judges sufficient.

The product team records each resulting decision in its own decision record. Tier 2 and Tier 3 mitigations are reviewed at PDAP Checkpoints and Gates:

- A Tier 2 mitigation MUST establish the risk level at Tier 1 or Tier 3.
- A Tier 3 mitigation MUST include a regular forum for technical alignment discussions, a defined meeting frequency, and a mechanism for conflict resolution. TASC is the default venue for resolving conflicts. The plan MUST also state who the product intends to engage, what it believes a resolution looks like, and how much support it asks of TASC.

#### Gate 2 Interoperability Determination

At Gate 2, TASC makes the interoperability determination that PDAP v3.0 assigns to it, as set out in the Role of TASC in the PDAP directive [GA4GH-REC-06]. The interoperability claims a product demonstrates at Gate 2 MUST cover the interoperability profile for its type (Section 2.3). Where the product completes Checkpoint 2, these are the claims agreed with TASC there.

### 3.2 Existing Active Products

This section applies to products on path 2: products under active development that are not maintained under PDAP v3.0, and minor and patch releases of any existing product.

**Assessment.** When a product enters path 2, the product team assesses it against the interoperability profile for its type (Section 2.3) and against the products it overlaps, using a checklist that TASC maintains for this purpose. The assessment SHOULD draw on feedback from implementers and domain experts. The output is a gap-closure plan that, for each gap, provides either a change that closes it or a justified divergence. The product team records these decisions in its decision record and shares the plan with TASC.

**Alignment.** A product is aligned when every identified gap is either closed or carries a divergence that TASC has judged sufficient. The product team documents remaining divergences in the product’s repository and on its website.

**Responsibility.** For a product under active development that is not maintained under PDAP v3.0, the Work Stream Lead decides whether and when it enters this path. The product team performs the assessment and closes the gaps. TASC reviews the plan and resolves conflicts that the teams involved cannot resolve between themselves.

**Minor and patch releases.** Before a minor release, the product team MUST check each new trial use or normative feature against the interoperability profile for its type and against other GA4GH products, and raise any overlap with TASC. Patch releases change only draft features or supporting material and need no assessment.

### 3.3 Existing Inactive Products

Products no longer under active development are not changed. GA4GH captures where each product diverges from the current GA4GH ecosystem, so that implementers know the limits of combining it with active products. This is an internal operational task and does not require TASC participation. The Work Stream Lead uses this record to decide whether the product needs active work. If it does, the product returns to active development only when a product team takes on that work, under path 2, or under path 1 for a major release.

## References

- [PDAP] [GA4GH Product Development and Approval Process v3.0](https://docs.google.com/document/d/1M4rsFHn0u-Qmtf5mdvPj_0J9j4R4tGBxsBTKpB43mag/edit)
- [GAP-ANALYSIS] [GA4GH Strategic Roadmap 2020: Gap Analysis](https://www.ga4gh.org/document/strategic-roadmap-2020/)
- [ROADMAP] [GA4GH Strategic Road Map](https://www.ga4gh.org/about-us/strategic-road-map/) (accessed 7 July 2026)
- [TAXONOMY] [GA4GH Product Taxonomy](https://docs.google.com/document/d/1u5-Jip4fZvWRNpmS3LAACJ1fnIOvGaqp7og2sDMplE0/edit?tab=t.0)
- [GA4GH-REC-04] [TASC Technical Specification Development](https://github.com/ga4gh/TASC/blob/main/recommendations/GA4GH-REC-04%20Technical%20Specification%20Development.md)
- [GA4GH-REC-06] [Role of TASC in the PDAP](https://github.com/ga4gh/TASC/blob/main/recommendations/GA4GH-REC-06%20Role%20of%20TASC%20in%20PDAP.md)

## Related ADRs

- [TASC-ADR-008] [Every GA4GH Technical Product Must Provide a Starter Kit](https://github.com/ga4gh/TASC/blob/main/adr/TASC-ADR-008%20Require%20a%20Starter%20Kit.md)
- [TASC-ADR-009] [Every GA4GH Technical Product Must Have a Conformance Suite](https://github.com/ga4gh/TASC/blob/main/adr/TASC-ADR-009%20Require%20a%20Conformance%20Suite.md)
- [TASC-ADR-011] [Adoption of the TASC Interoperability Framework](https://github.com/ga4gh/TASC/blob/main/adr/TASC-ADR-011%20Adopt%20the%20Interoperability%20Framework.md)
