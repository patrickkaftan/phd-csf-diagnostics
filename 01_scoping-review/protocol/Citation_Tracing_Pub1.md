# Citation Tracing Plan – Pub. 1 (Scoping Review)

**Version:** 1.0  
**Date:** 2026-12-10  
**Author:** Patrick Kaftan  
**Protocol:** phd-csf-diagnostics/01_scoping-review/protocol/SLR_Protocol_Pub1.md  

> This plan is timestamped and committed to Git prior to the commencement of citation tracing (Protocol §6.5). It declares its deviations from Protocol §6.5 in Section 2. Any further deviation from this plan will be transparently declared (Appendix A).

---
## 1. Purpose

Citation tracing is intended to find inference mechanisms that were not captured by the database search (recall gap due to Block A, omission of "diagnosis", exclusion of IEEE Xplore / ACM DL; Protocol §5.1, §5.2, §10). The aim is not completeness per paradigm, but a targeted broadening of the range of methods, in particular for mechanisms that integrate both knowledge sources (TF3).

## 2. Relation to the protocol and deviations

**Protocol §6.5 (unchanged):** After completion of Phase 2, backward search in the reference lists of all included papers and forward search via WoS / Google Scholar; same eligibility criteria; tracing hits reported as "additional records" in the PRISMA flow diagram.

**Deviations (for the paper appendix):**

1. **Subset of seeds** instead of all includes: 5 of 33 studies (Section 3).
2. **Title level not logged individually**, only counted. Abstract level is logged individually (Section 5).
3. **Forward search via the publisher page of each seed** instead of WoS / Google Scholar (Protocol §6.5; Section 3).
4. **One generation:** includes from the tracing do not themselves become seeds.

**Rationale:** The review maps the breadth of inference mechanisms. Among the 33 charted studies, 8 are CIG (24 %) and 10 are standard BN (30 %), together 18 of 33 (55 %); counted by `Specific_Mechanism` in `charting_table.xlsx`. Tracing from these families would enrich them further without increasing the diversity of methods. The restriction is implemented through predefined rules, not through individual judgements.

## 3. Seed selection

**Rule S1:** `Integration_Both_Sources_TF3 = Yes` (guideline knowledge and EHR data are both integrated in the knowledge structure or the inference mechanism).
**Rule S2:** Studies of the **CIG** and **standard BN** families are not used as seeds, because both families are strongly represented among the includes (Section 2).

**Definitions**
- **CIG:** machine-executable formalisation of a guideline as a workflow or rule model (e.g. PROforma, Asbru, GLIF, Arden Syntax, OWL-based CIG models).
- **Standard BN:** Bayesian network with a static structure for probabilistic inference, without a temporal structure (DBN) and without causal/counterfactual inference (do-operator). **Dynamic BNs and causal BNs are not standard BNs** and are not affected by S2.

**Application (charting status 2026-12-01):** 7 studies with TF3 = Yes. Excluded by S2 are P001+P023+P029+P230 (standard BN) and P114 (standard BN). None of the TF3 = Yes studies is a CIG, so S2 currently does not affect the CIG criterion; it is retained for transparency.

| Seed | Year | Mechanism (charting) | Paradigm |
|---|---|---|---|
| P062 | 2023 | Knowledge graph (RDF), rule-based, twin cohort from real-world data | Rule-based (Hybrid) |
| P096 | 2025 | Dynamic Bayesian network | Probabilistic |
| P111 | 2025 | Causal Bayesian network, counterfactual inference | Causal |
| P112 | 2025 | Neuro-symbolic system, knowledge graph + weighted rule system | Rule-based (Hybrid) |
| P262 | 2026 | Logic Tensor Network | Embedding (Hybrid) |

For each seed, backward (reference list of the seed) and forward (studies citing the seed) tracing is performed. All records are screened; there is no stopping rule and no skip rule. One generation (no seeds from tracing includes).
The source for each seed is the seed pdf ("References") and publisher page of the seed ('Cited by" / "Citations"). For each seed, the following is documented: publisher, URL, date of retrieval, number of references and citations.

## 4. Procedure per reference or citing study

1. **Screen the title.** Clearly not relevant → discard (counted only). **Uncertain → proceed.**
2. **Deduplication check** against the existing corpus (N = 295, including Phase 1 exclusions) and against the tracing hits themselves. Records that have already been screened are not reassessed; the earlier decision stands.
3. **Read the abstract** and assess against I1–I7 / E1–E7. **Uncertain → full text.** Record the result in the tracing log (Section 5).
4. **Full text** as in Phase 2: new ID from P301, `Source = citation_backward` or `citation_forward`, `Seed_ID = Pxxx`, I1–I7, Exclusion_Reason, Rationale, consensus with Dr. Sure for records marked `Consensus_Required = Yes` as in Phase 2 (Protocol §6.4; deviation D5), same rules R-I2.1–R-I5.4.
5. **Charting** of the new includes as for the others. Dr. Sure independently charts 20 % of the tracing includes, in addition to the ongoing sample from the 39 reports of the database corpus.

## 5. Documentation

- **Seed list** with selection rationale (Section 3).
- **Tracing log** `phd-csf-diagnostics/01_scoping-review/screening/citation_tracing_log.xlsx`, sheet `Tracing_Log`: one row per abstract read, with DOI, seed ID, direction (backward/forward), decision (full text / exclude), code (E1–E7), date. Sheet `Seeds` holds the per-seed retrieval documentation (Section 3).
- **Counts per seed and direction** (same file, sheet `Counts`): total references or citing records, titles discarded, deduplication hits, abstracts read, abstract includes (→ full text), full-text includes.
- **PRISMA-ScR flow diagram:** second identification stream "Citation searching" in the "other methods" column.

## 6. Limitations

- Tracing finds only literature linked by citation; method families in other communities are reached only to a limited extent. The protocol wording "addresses recall loss" should be read as "partially mitigates".
- The seed selection deliberately counteracts the overrepresentation of CIG and BN, but may introduce other biases. 
- The title level is not logged individually; title selection is therefore not reproducible. "Uncertain → proceed" limits the loss of recall, but not the lack of traceability.
