# Assembly Statistics

| Metric            | D1 (Oxic)  | D3 (Hypoxic) |
|-------------------|------------|--------------|
| Total contigs     | 201,149    | 178,662      |
| Total length      | 255.9 Mbp  | 243.1 Mbp    |
| N50               | 1,496 bp   | 1,659 bp     |
| Largest contig    | 150,282 bp | 343,433 bp   |
| # contigs ≥ 5 kbp | 5,432      | 5,306        |
| GC content        | 47.39%     | 48.64%       |

---
---
![bar_bins](https://github.com/user-attachments/assets/a3c4f008-bb92-4f9c-920f-a41922487d15)
---
## Mapped Reads per Bin by Sample

The bar plot above visualizes the number of mapped reads for each genomic bin across two samples, **D1** and **D3**.

### Interpretation:
- Most bins derived from the D1 dataset (bins prefixed with `D1_`) generally show higher mapped reads in the **D1** sample compared to **D3**. This suggests that these bins are more representative of the microbial communities present in the D1 environment.
- Conversely, some bins derived from the D3 dataset (bins prefixed with `D3_`), such as `D3_bin10`, exhibit substantially higher mapped reads in the **D3** sample. This indicates site-specific enrichment and suggests that these bins may be more prevalent or unique to the D3 environment.
- This differential abundance pattern highlights potential biological or environmental differences between the two sample sites. Certain bins are more prevalent in their corresponding original sample, which is an expected outcome if the binning process accurately captured distinct microbial communities.
- The plot confirms that many bins have higher mapped reads in their originating site, which supports the quality of binning and mapping. This is a positive indication that the binning process was successful in capturing distinct microbial populations.
- The strikingly higher abundance of `D3_bin10` in D3 (compared to D1) suggests it may represent a microbial population or genomic feature unique or more abundant in that site. This could be due to specific environmental conditions or ecological niches present in D3.
- Bins with similar mapped read counts across both samples might indicate shared or ubiquitous populations. These bins could represent microbial communities that are common to both environments, suggesting a degree of overlap in the microbial composition.


