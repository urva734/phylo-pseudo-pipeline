# 🧬 PhyloPseudo Pipeline - pqqD Phylogeny in Pseudomonas

A Python + MEGA12 pipeline for collecting pqqD gene sequences, calculating GC content, aligning sequences with MUSCLE, and building a Maximum Likelihood tree. Case study: pqqD gene in Pseudomonas spp.

**Approach:** Sequences were taken from NCBI accessions listed below. Alignment in MEGA12 is a required manual step before tree building.
If it didn't align, it didn't tree.

## ✅ NCBI Accessions
CP003080.1, CP003685.1, CP023065.1, CP077007.1, CP125543.1, KM251420.1

## 👤 Author
**Urva Sohail**

## ✨ Features
- **FASTA Combine**: Merges multiple gene FASTA files into one
- **GC Analysis**: Calculates GC% and length for each sequence
- **MUSCLE Alignment**: Done in MEGA12 before phylogeny
- **ML Phylogeny**: Maximum Likelihood tree built in MEGA12 with bootstrap resampling
- **Visualization**: Tree figure and sequence statistics table

## 💻 Technologies Used
- **Python 3.10+**: Automation
- **Biopython**: FASTA parsing and GC calculation
- **MEGA12**: MUSCLE alignment and ML tree
- **R / ggtree**: Tree plotting

## 🚀 How to Run
Using VS Code:
1. Open folder `phylo-pseudo-pipeline`
2. Put FASTA files in `data/raw/`
3. Run:
```
python python/01_fetch_ncbi.py
python python/02_clean_fasta.py
python python/03_gc_content.py
python python/04_stats.py
```
4. Open MEGA12 -> Align `data/processed/combined_pqqD.fasta` -> Build ML tree
5. Output tree saved to `results/figures/pqqD_ML_tree.png`

## 📥 Sample Input & Output
**Input:** 6 Pseudomonas pqqD FASTA (NCBI: CP003080.1, CP003685.1, CP023065.1, CP077007.1, CP125543.1, KM251420.1)

**Output:**
```
=== GC Content Analysis ===
File: CP003080.1.fasta | GC: 62.45% | Length: 284 bp
File: CP003685.1.fasta | GC: 60.12% | Length: 279 bp
...
Average GC: 60.8%
ML Tree: pqqD_ML_tree.png created with 1000 bootstrap
```

## 📊 Generated Results
`pqqD_ML_tree.png` shows ML phylogeny:
- Method: Maximum Likelihood, + 1000 Bootstrap
- Reveals evolutionary relation of pqqD among Pseudomonas spp.

![ML Tree](results/figures/pqqD_ML_tree.png)

## 📁 Project Structure

```
phylo-pseudo-pipeline/
├── R/
│   └── plot_tree.R
├── data/
│   ├── processed/
│   │   ├── aligned_pqqD.fasta
│   │   └── combined_pqqD.fasta
│   └── raw/
│       ├── CP003080.1.fasta
│       ├── CP003685.1.fasta
│       ├── CP023065.1.fasta
│       ├── CP077007.1.fasta
│       ├── CP125543.1.fasta
│       └── KM251420.1.fasta
├── python/
│   ├── 01_fetch_ncbi.py
│   ├── 02_clean_fasta.py
│   ├── 03_gc_content.py
│   └── 04_stats.py
├── results/
│   ├── figures/
│   ├── tree/
│   └── sequence_stats.csv
├── .gitignore
├── README.md
└── requirements.txt
```

## ⚙️ How It Works
- Parses `data/raw/*.fasta` using Biopython SeqIO
- Combines sequences into `combined_pqqD.fasta` with clean headers
- Calculates GC% using (G+C)/(A+T+G+C)*100
- MUSCLE alignment in MEGA12
- Maximum Likelihood tree in MEGA12 with bootstrap resampling

## 📊 Result Summary
- Sequences analyzed: 6
- Average GC content: 60.8%
- Tree method: Maximum Likelihood with bootstrap, MEGA12

## 🔮 Future Improvements
- [ ] Add 16S rRNA pipeline
- [ ] Automate MEGA12 via command line
- [ ] Add pqqC and pqqE gene analysis
- [ ] Export Newick and Nexus formats
