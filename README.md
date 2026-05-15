# Kunitz Domain HMM Pipeline
Ahmed Mohamed Eisa Abdelhafize  
Master’s in Bioinformatics – University of Bologna  
## Building and Validating a Hidden Markov Model (HMM) for the Kunitz Protein Domain (PF00014)
--
# Project Overview
In this project, I built a complete computational pipeline to construct and validate a Hidden Markov Model (HMM) for the Kunitz protease inhibitor domain (PF00014).  
The main goal was to start from experimentally solved protein structures, clean and refine the dataset, perform structural alignment, and finally generate a reliable HMM that can recognize Kunitz-domain proteins from large protein databases.
The workflow combines:
- Protein structure collection from the Protein Data Bank (PDB)
- Dataset cleaning and redundancy reduction
- Structural alignment
- HMM construction using HMMER
- Validation using curated UniProtKB/Swiss-Prot datasets
One of the main advantages of this approach is that the model was built from structurally validated proteins rather than sequence data alone, which improved the reliability of the final profile.
---
# Main Results
- Initial PDB structures retrieved: **135**
- Structures remaining after filtering: **58**
- MMseqs2 representative clusters: **16**
- Final validated clusters after structural refinement: **13**
## Final HMM Statistics
- Match states (mlen): **55**
- Alignment length (alen): **65**
- Effective number of sequences (eff_nseq): **1.55**
- Relative entropy: **1.011 bits per position**
## Conserved Features Identified
The final alignment clearly showed several important conserved characteristics of the Kunitz fold:
- Six invariant cysteines at positions:
  - **4, 13, 29, 37, 50, and 54**
- Conserved G-X-C inhibitory loop motif
- Conserved aromatic and hydrophobic residues
- Glycine-rich beta-hairpin region
These conserved features confirmed that the final alignment captured both the structural and functional properties of the Kunitz family.
---
# Validation Results
The HMM was tested using:
- **398 positive Kunitz proteins**
- **574,229 reviewed negative proteins** from UniProtKB/Swiss-Prot
## Best Threshold
- Optimal E-value threshold: **1e-05**
- MCC: **0.989**
- Q2 Accuracy: **0.999**
- True positives detected: **397 / 398**
The model showed very strong performance even when tested against a very large negative dataset.
Some highly divergent or weakly conserved proteins produced borderline scores, including:
- Q8WPG5
- A0A1Q1NL17
- D3GGZ8
A few proteins from the negative dataset also produced weak matches because of cysteine-rich regions or partial structural similarity to Kunitz proteins.
---
# RCSB PDB Query
```text
Identifier = "PF00014"
AND Annotation Type = "Pfam"
AND Data Collection Resolution <= 3.5
AND Polymer Entity Sequence Length > 40
AND Polymer Entity Sequence Length < 80
```
## Why I Used These Filters
The Pfam identifier PF00014 corresponds to the Kunitz/Bovine pancreatic trypsin inhibitor domain.
I used these filters to:
- keep only high-quality X-ray structures
- focus on monodomain Kunitz proteins
- avoid multidomain proteins
- remove incomplete or excessively long chains
--
# Pipeline Workflow
```text
PDB Query (135 structures)
        ↓
Sequence filtering and FASTA preparation
        ↓
58 filtered sequences
        ↓
MMseqs2 clustering
        ↓
16 representative clusters
        ↓
Representative chain extraction
        ↓
mTM-align structural alignment
        ↓
Removal of structural outliers:
1D0DA, 5YVUA, 5YW1A
        ↓
13 validated clusters
        ↓
HMM construction using HMMER
        ↓
Validation against Swiss-Prot datasets
        ↓
Optimal threshold: 1e-05
```
---
# Structural Refinement
After performing structural alignment with mTM-align, I found that three structures behaved as clear outliers:
| PDB ID | Reason |
|---|---|
| 1D0DA | Strong mismatch in the central region |
| 5YVUA | Poor structural superposition |
| 5YW1A | Introduced alignment noise |
Removing these structures significantly improved the quality and consistency of the final alignment.
This step showed why structural validation is important, since sequence similarity alone was not enough to identify problematic proteins.
---
# HMM Construction
The final structural alignment was converted into:
```text
kunitz.ali
```
Then I used HMMER to generate the profile Hidden Markov Model.
## Final Model Statistics
```text
nseq: 13
alen: 65
mlen: 55
eff_nseq: 1.55
relative entropy: 1.011 bits/position
```
The final model closely matched the expected size and conserved architecture of the Kunitz domain.
---
# Sequence Conservation Analysis
I analyzed the alignment using Skylign to visualize residue conservation across the family.
The sequence logo clearly showed:
- the six conserved cysteines responsible for the disulfide bridges
- the conserved inhibitory loop motif
- aromatic residues contributing to the hydrophobic core
- flexible glycine-rich regions involved in beta-hairpin formation
These observations confirmed that the generated HMM successfully captured the key structural and functional signatures of the Kunitz family.
---
# Software and Tools Used
- HMMER
- MMseqs2
- mTM-align
- Python
- AWK
- UniProtKB/Swiss-Prot
- RCSB Protein Data Bank
- Skylign
---
# Running the Pipeline
## Install Dependencies
```bash
conda install -c bioconda hmmer mtm-align numpy
```
## Run the Complete Pipeline
```bash
bash kunitz_pipeline.sh rcsb_pdb_custom_report_20260426125130.csv pdb_seqs.clust
```
---
# Required Input Files
| File | Description |
|---|---|
| rcsb_pdb_custom_report_20260426125130.csv | PDB custom report containing IDs, chains, and sequences |
| pdb_seqs.clust | MMseqs2 clustering output |
---
# Output Files

| File | Description |
|---|---|
| kunitz.hmm | Final profile HMM |
| kunitz.ali | Final structural multiple alignment |
| kunitz_set_*.results | Validation results |
| pdb_id.rep | Representative structures |
| kunitz_dataset/ | Cleaned single-chain PDB files |
---
# Reproducing the Results
```bash
# Run the automated pipeline
bash kunitz_pipeline.sh rcsb_pdb_custom_report_20260426125130.csv pdb_seqs.clust
# Inspect generated files
less kunitz.hmm
less kunitz_set_1.results
```
---
# Conclusion
This project allowed me to build a complete workflow that connects protein structural analysis with probabilistic sequence modeling.
By combining:
- structural validation,
- redundancy reduction,
- multiple structure alignment,
- and HMM-based profile construction,
I was able to generate a robust model capable of recognizing Kunitz-domain proteins with very high sensitivity and specificity.
The final HMM can be useful for:
- automated genome annotation,
- remote homolog detection,
- and identifying potential protease inhibitors in newly sequenced organisms.
---
# References
1. Steinegger M, Mirdita M, Söding J. MMseqs2 enables sensitive protein sequence searching for the analysis of massive data sets. Nature Biotechnology. 2017.
2. Eddy SR. Profile hidden Markov models. Bioinformatics. 1998.
3. Dong R, Pan S, Peng Z, Zhang Y, Yang J. mTM-align: fast and accurate multiple protein structure alignment. Bioinformatics. 2018.
4. UniProt Consortium. UniProt: the universal protein knowledgebase. Nucleic Acids Research. 2023.
5. Wheeler TJ, Clements J, Finn RD. Skylign: informative sequence logos for alignments and HMMs. BMC Bioinformatics. 2014.
