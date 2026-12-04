# Database Search & Functional Annotation of Human Insulin (`NP_000198.1`)

## 1. Search Parameters Recorded
* **Query Sequence:** `NP_000198.1` — *insulin preproprotein [Homo sapiens]* (110 amino acids)
* **BLAST Program:** `blastp` (Protein-Protein BLAST)
* **Database:** `ClusteredNR` (NCBI Clustered Non-Redundant Protein Database)
* **Job Request ID (RID):** `H4GZKKB3016`
* **Scoring & Algorithm Settings:** Matrix `BLOSUM62`, Expect (E-value) threshold `0.05`, Word size `5`, Compositional adjustments: Conditional compositional score matrix adjustment

---

## 2. Annotation Table of Top Matches

| Rank | Accession | Representative Organism / Taxon | Protein Description | Max Score | Query Cover | E-value | Percent Identity | Length (aa) |
| :--- | :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| 1 | `NP_001008996.1` | Primates (*Pan troglodytes* / Chimpanzee & 11 species) | Insulin preproprotein | 221 | 100% | 1e-72 | 98.18% | 110 |
| 2 | `XP_034787832.1` | Primates (*Pan paniscus* / Bonobo & 3 species) | Insulin preproprotein | 224 | 100% | 2e-72 | 99.09% | 204 |
| 3 | `XP_011719619.2` | Primates (*Macaca nemestrina* & 5 species) | Insulin isoform | 221 | 100% | 4e-72 | 98.18% | 153 |
| 4 | `XP_008002825.1` | Green monkey (*Chlorocebus sabaeus*) | Insulin isoform | 218 | 100% | 5e-71 | 97.27% | 144 |
| 5 | `XP_017743290.1` | Old World monkeys (*Rhinopithecus bieti* & 4 species) | Insulin preproprotein | 218 | 100% | 1e-70 | 97.27% | 147 |
| 6 | `PNJ16423.1` | Primates (*Pongo abelii* / Orangutan & 4 species) | INS isoform | 191 | 100% | 1e-60 | 88.18% | 98 |
| 7 | `NP_001353985.1` | Rabbits (*Oryctolagus cuniculus* & 2 species) | Insulin preproprotein | 173 | 100% | 2e-53 | 86.36% | 110 |
| 8 | `NP_062002.1` | Rodents (*Rattus norvegicus* / Rat & 7 species) | Insulin-1 preproprotein | 171 | 100% | 1e-52 | 82.73% | 110 |

---

## 3. Biological Interpretation of Hits
* **Statistical Significance (E-values & Query Coverage):** Every top match shows an E-value between `1e-72` and `1e-52` with `100%` query coverage across the 110-amino-acid human insulin preproprotein. E-values near zero confirm true evolutionary homology rather than random sequence similarity.
* **High Sequence Conservation in Primates (97%–99% Identity):** Great apes (`NP_001008996.1`, `XP_034787832.1`) and Old World monkeys (`XP_011719619.2`, `XP_008002825.1`) share over `97%` amino acid identity with human insulin. This reflects strong purifying selection preserving the signal peptide, B-chain, C-peptide, and A-chain structure needed for insulin receptor binding.
* **Functional Divergence Across Mammals (82%–86% Identity):** Non-primate mammals such as rabbits (`NP_001353985.1`, `86.36%`) and rodents (`NP_062002.1`, `82.73%`) show slightly lower overall identity because the connecting **C-peptide** mutates faster during evolution, whereas the mature **A-chain and B-chain** (and the six cysteine residues forming disulfide bridges) remain strictly conserved to maintain glucose-regulating hormone activity.
* **ClusteredNR Insights:** Because `ClusteredNR` groups sequences at ≥90% identity and ≥90% length, the top cluster (`NP_001008996.1`) represents 17 identical or near-identical primate insulin sequences across 11 species, including human (`NP_000198.1`).

---

## Files in This Repository
* `H4GZKKB3016-Alignment-HitTable.csv` — Raw BLAST hit table downloaded from NCBI (`RID: H4GZKKB3016`).
* `README.md` — Recorded search parameters, top-hit annotation table, and evolutionary/functional interpretation.

*Created by Vinothini M as part of the UpStartInterns Bioinformatics Internship.*
