# Comparative Metagenomic Analysis: Oxic (D1) vs Hypoxic (D3) Environments

## Sample Context

Samples were collected from two distinct environments in the Gulf of Mexico:

- **D1 (Oxic)**: Oxygen-rich zone.
- **D3 (Hypoxic)**: Low-oxygen zone.

Oxic conditions typically support aerobic microbes with faster growth rates, leading to more diverse microbial communities. In contrast, hypoxic zones favor anaerobic or facultative organisms. Comparing assemblies from these environments allows us to understand how oxygen availability influences microbial community composition and assembly quality.

---

## Assembly Statistics

| Metric            | D1 (Oxic)  | D3 (Hypoxic) |
|-------------------|------------|--------------|
| Total contigs     | 201,149    | 178,662      |
| Total length      | 255.9 Mbp  | 243.1 Mbp    |
| N50               | 1,496 bp   | 1,659 bp     |
| Largest contig    | 150,282 bp | 343,433 bp   |
| # contigs ≥ 5 kbp | 5,432      | 5,306        |
| GC content        | 47.39%     | 48.64%       |

![Assembly Statistics](https://github.com/user-attachments/assets/c6931271-4120-4324-8ef7-d312780d8dbf)

### Interpretation

- **Total Contigs**: D3 has fewer contigs than D1, indicating a less fragmented assembly.
- **N50**: D3's higher N50 suggests longer contigs, reflecting better assembly continuity.
- **Largest Contig**: D3's largest contig is significantly longer, further supporting higher assembly quality.
- **GC Content**: Slightly higher in D3, which may reflect differences in microbial composition.

These metrics collectively suggest that the hypoxic sample (D3) yielded a more contiguous and higher-quality assembly compared to the oxic sample (D1).

---

## Bin Abundance and Mapping Efficiency

![Bin Abundance](https://github.com/user-attachments/assets/a3c4f008-bb92-4f9c-920f-a41922487d15)

### Interpretation

- **D3 Bins**: Bins like `D3_bin10` and `D3_bin18` show high read counts, indicating both abundance and well-assembled genomes.
- **D1 Bins**: Generally exhibit lower read counts, possibly due to fragmented assemblies scattering reads across multiple contigs.

The higher mapping efficiency in D3 suggests that its better assembly quality facilitates more accurate binning and read assignment.

---

##  Taxonomic Classification of MAGs

![MAGs per Phylum](https://github.com/user-attachments/assets/5c58b806-9c05-45ee-ad9c-7e86ac928605)

### Interpretation

Using GTDB-Tk for classification:

- **Actinomycetota**: Includes bins like `D1_bin14`, `D1_bin2`, and `D1_bin24`.
- **Planctomycetota**: Includes `D1_bin4` and `D3_bin32`.
- **Novel Bins**: `D3_bin10` and `D3_bin18` lack close references, indicating potential novel taxa.

These findings highlight the presence of both known and potentially novel microbial lineages, with D3 showing greater taxonomic novelty.

---

##  Genome Similarity: ANI vs. MSA Percent

![ANI vs. MSA Percent](https://github.com/user-attachments/assets/693efb4d-0f1f-4401-8352-3b6e1d2f8198)

### Interpretation

- **High ANI & MSA**: Bins like `D1_bin2` and `D1_bin24` are closely related to known genomes, indicating high-quality assemblies.
- **Low MSA**: Bins such as `D3_bin10` and `D3_bin18` have lower MSA percentages, suggesting novel taxa with less similarity to known genomes.

This analysis confirms the presence of both well-characterized and novel microbial genomes in the samples.

---

## Relative Evolutionary Divergence (RED)

![RED Values](https://github.com/user-attachments/assets/88f84bfc-8e6b-4577-b610-5dcbf963d009)

### Interpretation

- **High RED**: `D1_bin14` (Actinomycetota) has a RED value around 0.983, indicating recent diversification.
- **Moderate RED**: Bins from Nitrospinota, Pseudomonadota, and Marinisomatota (all from D3) have RED values between 0.90 and 0.94.
- **Unclassified RED**: Some bins lack RED values due to low classification confidence.

Higher RED values suggest more recent evolutionary divergence, providing insights into the evolutionary history of these microbes.

---

##  Functional Annotation with Prokka

![Functional Annotation](https://github.com/user-attachments/assets/27a634f9-622b-4cd6-85f7-87dcced82af3)

### Interpretation

- **CDS Counts**: Bins like `D1_bin4` and `D3_bin32` have high coding sequence counts, indicating larger genomes or more genes.
- **tRNA Counts**: Slightly higher in D3 bins, suggesting greater translational capacity.
- **rRNA Counts**: Generally low across bins, as expected.

These differences reflect variations in genome complexity and potential functional capabilities between the samples.

---

##  Top 10 Genes in Oxic and Hypoxic Conditions

### Oxic Condition

| Gene  | Mapped Reads |
|-------|--------------|
| atpB  | 9619         |
| pth   | 9619         |
| guaB  | 9619         |
| argG  | 9619         |
| guaA  | 9619         |
| truB  | 9619         |
| truA  | 9619         |
| hisD  | 9619         |
| metK  | 9619         |
| pyrG  | 9619         |

![Top Genes Oxic](https://github.com/user-attachments/assets/9b713abd-b163-46f5-b4e7-97fb0462d6b1)

### Hypoxic Condition

| Gene   | Mapped Reads |
|--------|--------------|
| argG   | 13957        |
| metK   | 13957        |
| pyrG   | 13957        |
| pth    | 13957        |
| btuD_1 | 13957        |
| btuD_2 | 13957        |
| hisD   | 13957        |
| guaA   | 13957        |
| miaB   | 13957        |
| atpB   | 13957        |

![Top Genes Hypoxic](https://github.com/user-attachments/assets/9669fc1a-51da-4a53-a6c4-6b299cc68093)

### Interpretation

- **Shared Genes**: Core genes like `atpB`, `argG`, `hisD`, and `pyrG` are highly expressed in both conditions, indicating essential functions.
- **Hypoxic-Specific Genes**: Elevated expression of `btuD` and `miaB` in hypoxic conditions suggests adaptations to low oxygen environments.

These patterns demonstrate how microbial communities adjust gene expression in response to environmental oxygen levels.

---

## Concluding Remarks

### Implications for Downstream Analysis

- **High-Quality Assemblies**: D3's better assembly metrics (higher N50, fewer contigs) facilitate more reliable genome binning and functional annotation.
- **Taxonomic Assignments**: Better assemblies improve classification accuracy with tools like GTDB-Tk.
- **Functional Insights**: Enhanced assemblies allow for more comprehensive identification of genes and metabolic pathways.

### Limitations

- **Assembly Errors**: Even high-quality assemblies may contain gaps or misassemblies, potentially affecting downstream analyses.
- **Future Improvements**: Incorporating long-read sequencing technologies could address current assembly limitations.

### Conclusion

This comparative metagenomic analysis reveals significant differences in microbial community composition and functional potential between oxic and hypoxic environments. The hypoxic sample (D3) not only gave a higher-quality assembly but also showed greater taxonomic novelty and distinct gene expression patterns, underscoring the impact of oxygen availability on microbial ecosystems.

---
