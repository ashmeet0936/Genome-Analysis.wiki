# Assembly Statistics

| Metric            | D1 (Oxic)  | D3 (Hypoxic) |
|-------------------|------------|--------------|
| Total contigs     | 201,149    | 178,662      |
| Total length      | 255.9 Mbp  | 243.1 Mbp    |
| N50               | 1,496 bp   | 1,659 bp     |
| Largest contig    | 150,282 bp | 343,433 bp   |
| # contigs ≥ 5 kbp | 5,432      | 5,306        |
| GC content        | 47.39%     | 48.64%       |

![image](https://github.com/user-attachments/assets/c6931271-4120-4324-8ef7-d312780d8dbf)

---

### Assembly Quality Comparison: D1 (Oxic) vs D3 (Hypoxic)

Two common metrics used to assess metagenome assembly quality are **total contigs** and **N50**.

The **total number of contigs** reflects how fragmented an assembly is. Simply put, it tells us how many contiguous sequences the assembler was able to generate. For sample **D1 (oxic)**, the assembly produced approximately **201,000 contigs**, while **D3 (hypoxic)** yielded around **179,000 contigs**. In general, having fewer contigs suggests a more contiguous and less fragmented assembly, which makes downstream analysis more reliable.

The **N50** value provides another key perspective—it is the contig length at which 50% of the total assembly is contained in contigs of that length or longer. A higher N50 usually means that the assembly has longer average contigs. For D1, the N50 was approximately **1.5 kb**, while D3 showed a slightly higher N50 of about **1.7 kb**.

_**Interpretation**_

Together, these metrics suggest that **D3’s assembly is more contiguous** than D1’s. It has fewer contigs and a higher N50, indicating that the assembler was able to reconstruct longer stretches of DNA more consistently in the hypoxic sample. On the other hand, **D1 appears more fragmented**, with a greater number of shorter contigs overall.

These differences may reflect variations in microbial community complexity or DNA quality between oxic and hypoxic environments in the Gulf of Mexico.

---

_The bar plot below visualizes the number of mapped reads for each genomic bin across two samples, **D1** and **D3**._

![bar_bins](https://github.com/user-attachments/assets/a3c4f008-bb92-4f9c-920f-a41922487d15)

---

_**Interpretation:**_
- Most bins derived from the D1 dataset (bins prefixed with `D1_`) generally show higher mapped reads in the **D1** sample compared to **D3**. This suggests that these bins are more representative of the microbial communities present in the D1 environment.
- Conversely, some bins derived from the D3 dataset (bins prefixed with `D3_`), such as `D3_bin10`, exhibit substantially higher mapped reads in the **D3** sample. This indicates site-specific enrichment and suggests that these bins may be more prevalent or unique to the D3 environment.
- This differential abundance pattern highlights potential biological or environmental differences between the two sample sites. Certain bins are more prevalent in their corresponding original sample, which is an expected outcome if the binning process accurately captured distinct microbial communities.
- The plot confirms that many bins have higher mapped reads in their originating site, which supports the quality of binning and mapping. This is a positive indication that the binning process was successful in capturing distinct microbial populations.
- The strikingly higher abundance of `D3_bin10` in D3 (compared to D1) suggests it may represent a microbial population or genomic feature unique or more abundant in that site. This could be due to specific environmental conditions or ecological niches present in D3.
- Bins with similar mapped read counts across both samples might indicate shared or ubiquitous populations. These bins could represent microbial communities that are common to both environments, suggesting a degree of overlap in the microbial composition.

### Linking Assembly Quality to Bin Abundance and Biological Interpretation

One of the key advantages of a high-quality assembly—reflected in metrics like fewer contigs and a higher N50—is that it often leads to more complete and accurate genome binning. In the case of our hypoxic sample (**D3**), the stronger assembly likely allowed the recovery of longer, more intact genome fragments. This, in turn, enabled a larger proportion of metatranscriptomic reads to map clearly and unambiguously to these bins. That’s why bins like `D3_bin10` and `D3_bin18` show such high read counts—they’re not only abundant but also well-represented in the assembly.

In contrast, the oxic sample (**D1**) presented a more fragmented assembly with many short contigs. This kind of fragmentation can scatter reads across multiple contigs and bins, lowering per-bin counts and making it more difficult to reconstruct full genome sequences or capture complete gene pathways. Even if the same taxa are present, they’re harder to assemble and map when the data is this fragmented.

These observations suggest clear differences in community structure between the samples. The hypoxic community in D3 seems both better assembled and more dominated by a few taxa, which could explain why it assembles more cleanly and supports stronger binning. This makes D3 a particularly attractive target for downstream functional analysis, especially of bins involved in hypoxia-related pathways like denitrification, sulfate reduction, and use of alternative electron acceptors. Bins like `D3_bin10` and `D3_bin18` are strong candidates for focused metabolic exploration, as they may carry key genes for survival in low-oxygen environments.

For D1, further improvements could be explored—such as tweaking assembly parameters (e.g. k-mer size), applying polishing tools, or even incorporating long-read data through hybrid assembly strategies. These could help generate longer contigs and improve overall binning resolution.

Ultimately, tying together assembly metrics and mapping success gives us both technical validation and biological insight. Where the data assembles cleanly, the biology is easier to interpret—and where it's fragmented, we know where to dig deeper. This alignment helps us not only understand which taxa dominate each environment but also identify the genetic mechanisms that may explain why.

