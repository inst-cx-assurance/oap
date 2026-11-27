# Supplied standards and Body of Knowledge source register

Source-copy identification checked on 27 November 2026. This register records the supplied documents and the publication information printed in them. It does not claim an independent check for later editions, approval of a complete clause mapping, or ICxA Profile Conformance.

## Source precedence

The library readme identifies the twelve documents in its indexing folder as the ICxA standards set. Other library resources are informative guidance and create no additional requirements. The November 2026 library release retains both available implementation-guide revisions for use; a later guidance resource does not silently supersede a standard.

Repository behavior continues to be defined by its existing versioned specification, schemas and conformance fixtures. This documentation refresh changes none of those artifacts or the licensing terms. Released status below describes the source resource, not a new software release or profile approval.

Library usage note: _Read Me: Using this Library_, released November 2026; supplied PDF SHA-256 `edb0e825868c75c6597bbb037826108c2ff0fe45f1d5ae8fa5ac140f8578101a`.

## Documents identified

| Document                                                                            | Edition / version | Printed date | Role                                      | SHA-256 of supplied PDF                                            |
| ----------------------------------------------------------------------------------- | ----------------- | ------------ | ----------------------------------------- | ------------------------------------------------------------------ |
| ICXA-10000 Outcome Assurance - Fundamentals                                         | 2026 Rev 0        | 2026-05-01   | Standards suite                           | `32b34f5c0f8bc51f7d91c552f4b35f6436fb805043e80671466d20311967dc96` |
| ICXA-10001 Outcome Assurance - Requirements                                         | 2026 Rev 0        | 2026-05-01   | Standards suite                           | `4b83e68220ca59ab652cb0329c5a7fa1f6177846c8781363dc8a9d8388a58acb` |
| ICXA-10002 Outcome Assurance - Evidence Requirements                                | 2026 Rev 0        | 2026-05-01   | Standards suite                           | `a3dce1f4e5e8674f9bbf372ec4e8e8776a3a3939e98ab07e0287f4a47a51ca6d` |
| ICXA-10003 Outcome Assurance - Guidance                                             | 2026 Rev 0        | 2026-05-01   | Standards suite; guidance informative     | `7c3ed4cff86f6b091347671e5636bb2a634a6a7cd45028fd9f420b2c0fa30401` |
| ICXA-20100 Commissioning & Outcome Execution - Concepts, Principles, and Model      | 2026 Rev 0        | 2026-07-06   | Standards suite                           | `e9007b7ac4b28c4394d965d7549a5ea9bbe4eae768d6af3867cf61ab0f37c55a` |
| ICXA-20101 Commissioning & Outcome Execution - Requirements                         | 2026 Rev 0        | 2026-07-06   | Standards suite                           | `bb4ce7ac12c378e477c62e7f0f7158abf050b35febabcb9c1b0c3ef2ac5c74f1` |
| ICXA-20102 Commissioning & Outcome Execution - Vocabulary                           | 2026 Rev 0        | 2026-07-06   | Standards suite                           | `6e1320bf721d17be31fecc3426a18e341f18c57ceaed218c9675457fe626964c` |
| ICXA-20103 Commissioning & Outcome Execution - Guidance and Implementation Examples | 2026 Rev 0        | 2026-07-06   | Standards suite; guidance informative     | `3e75fb0c30e4ffa96837fae6ea78f95161f8e555d9ee28f3b804ce5c27ccfd15` |
| ICXA-20200 Operational Readiness - Concepts, Principles, and Model                  | 2026 Rev 0        | 2026-08-24   | Standards suite                           | `bf8b940e2e7cf1218b3a434bded608c2f5e0c4dade2d382e382cfce7fe30596b` |
| ICXA-20201 Operational Readiness - Requirements                                     | 2026 Rev 0        | 2026-08-24   | Standards suite                           | `a81036abfa82f03dd4f0f65f7c2ad3e50eca340e06286b8bfd600c92e3f59b18` |
| ICXA-20202 Operational Readiness - Vocabulary                                       | 2026 Rev 0        | 2026-08-24   | Standards suite                           | `3dd10278041cdc0b20f57e3526b75b8232e65fb678ec17674bd17f4f4a1c9e88` |
| ICXA-20203 Operational Readiness - Guidance and Implementation Examples             | 2026 Rev 0        | 2026-08-24   | Standards suite; guidance informative     | `82c0dc4f4b2953382d0d88ed190f84b90cb3aa6fcc288a1b9f99fe2365b55031` |
| ICXA-30010 Master Index and User Guide                                              | 1.1               | 2026-11-18   | Released informative navigation           | `1010b1c3d30ace76cdec3f9c343efb9430de2f69f673fe3b2bba2385ebde98cd` |
| ICXA-34230 Implementing the Open Completion and Readiness Protocol (OCRS)           | 1.0               | 2026-10-10   | Released informative implementation guide | `7f2b1b76f20bd233cf7d5f5132add9bafb1492315671b2d07ecc60d7e91222b1` |
| ICXA-34240 Implementing the Outcome Assurance Protocol (OAP)                        | 1.0               | 2026-10-10   | Released informative implementation guide | `f1297b6ac38043a26424156ebf6d3004001768d38e0fc741bdc03ee6ce4d05b7` |

## Implementation guidance

ICXA-34240 is the directly relevant Body of Knowledge implementation guide. ICXA-30010 provides library navigation. The guides describe the existing v0.1 exchange boundary and the project records that remain outside it; their examples and advice are not automatically new required fields or validator rules.

ICXA-34240 sections 3–4 describe the decision-chain records and mapping to the wider Outcome Assurance Case. The Case retains the full SBS and stage-gate plan, decision classification, acceptance/handover basis, and signed originals where the package has no dedicated record. OAP preserves structured references and decision history; a successful validation does not establish a signed human act or replace the Case.

The supplied ICXA-10000, ICXA-10001 and ICXA-10002 PDFs exactly match the full hashes in the baseline source-review record. ICXA-10003 and the ICXA-201xx PDFs differ from previously recorded PDF identities despite retaining Rev 0 labels. A changed file hash alone does not establish a changed requirement; these copies are recorded without rewriting normative mappings or validator behavior. The ICXA-202xx hashes match the prefixes recorded in that baseline.

## Distribution and review limits

This repository records bibliographic metadata, source identities and concise implementation notes. The original standards, Body of Knowledge PDFs, templates, spreadsheets and third-party ISO documents are not distributed here. A body of knowledge collection or navigation index is not a new repository dependency. Source identities should be rechecked when a cited document changes; any resulting behavioral or normative change requires its own compatibility and conformance review.
