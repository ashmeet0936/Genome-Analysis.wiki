### **Sample Context:**
The D1 samples were collected from an oxygen-rich (oxic) environment, whereas D3 came from a low-oxygen (hypoxic) zone. Oxic conditions tend to favor aerobes and faster growth rates, often yielding more complex mixtures of microbes, while hypoxic zones select for anaerobes and facultative organisms. Comparing assemblies from these two distinct milieus helps us see how oxygen availability shapes community composition and assembly quality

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

![image](https://github.com/user-attachments/assets/124dfa59-ff8b-4a40-9005-69b9f7db0491)

---

### Assembly Quality Comparison: D1 (Oxic) vs D3 (Hypoxic)

Two common metrics used to assess metagenome assembly quality are **total contigs** and **N50**.

The **total number of contigs** reflects how fragmented an assembly is. Simply put, it tells us how many contiguous sequences the assembler was able to generate. For sample **D1 (oxic)**, the assembly produced approximately **201,000 contigs**, while **D3 (hypoxic)** yielded around **179,000 contigs**. In general, having fewer contigs suggests a more contiguous and less fragmented assembly, which makes downstream analysis more reliable.

The **N50** value provides another key perspective—it is the contig length at which 50% of the total assembly is contained in contigs of that length or longer. A higher N50 usually means that the assembly has longer average contigs. For D1, the N50 was approximately **1.5 kb**, while D3 showed a slightly higher N50 of about **1.7 kb**.

_**Observations**_

Together, these metrics suggest that **D3’s assembly is more contiguous** than D1’s. It has fewer contigs and a higher N50, indicating that the assembler was able to reconstruct longer stretches of DNA more consistently in the hypoxic sample. On the other hand, **D1 appears more fragmented**, with a greater number of shorter contigs overall.

These differences may reflect variations in microbial community complexity or DNA quality between oxic and hypoxic environments in the Gulf of Mexico.

---



### Linking Assembly Quality to Bin Abundance and Biological Interpretation

One of the key advantages of a high-quality assembly—reflected in metrics like fewer contigs and a higher N50—is that it often leads to more complete and accurate genome binning. In the case of our hypoxic sample (**D3**), the stronger assembly likely allowed the recovery of longer, more intact genome fragments. This, in turn, enabled a larger proportion of metatranscriptomic reads to map clearly and unambiguously to these bins. That’s why bins like `D3_bin10` and `D3_bin18` show such high read counts—they’re not only abundant but also well-represented in the assembly.

In contrast, the oxic sample (**D1**) presented a more fragmented assembly with many short contigs. This kind of fragmentation can scatter reads across multiple contigs and bins, lowering per-bin counts and making it more difficult to reconstruct full genome sequences or capture complete gene pathways. Even if the same taxa are present, they’re harder to assemble and map when the data is this fragmented.

These observations suggest clear differences in community structure between the samples. The hypoxic community in D3 seems both better assembled and more dominated by a few taxa, which could explain why it assembles more cleanly and supports stronger binning. This makes D3 a particularly attractive target for downstream functional analysis, especially of bins involved in hypoxia-related pathways like denitrification, sulfate reduction, and use of alternative electron acceptors. Bins like `D3_bin10` and `D3_bin18` are strong candidates for focused metabolic exploration, as they may carry key genes for survival in low-oxygen environments.

Ultimately, tying together assembly metrics and mapping success gives us both technical validation and biological insight. Where the data assembles cleanly, the biology is easier to interpret—and where it's fragmented, we know where to dig deeper. This alignment helps us not only understand which taxa dominate each environment but also identify the genetic mechanisms that may explain why.

---
_The bar plot below visualizes the number of mapped reads from HTSEQ for each genomic bin across two samples, **D1** and **D3**._

![bar_bins](https://github.com/user-attachments/assets/a3c4f008-bb92-4f9c-920f-a41922487d15)

---

_**Interpretation:**_
- Most bins derived from the D1 dataset (bins prefixed with `D1_`) generally show higher mapped reads in the **D1** sample compared to **D3**. This suggests that these bins are more representative of the microbial communities present in the D1 environment.
- Conversely, some bins derived from the D3 dataset (bins prefixed with `D3_`), such as `D3_bin10`, exhibit substantially higher mapped reads in the **D3** sample. This indicates site-specific enrichment and suggests that these bins may be more prevalent or unique to the D3 environment.
- This differential abundance pattern highlights potential biological or environmental differences between the two sample sites. Certain bins are more prevalent in their corresponding original sample, which is an expected outcome if the binning process accurately captured distinct microbial communities.
- The plot confirms that many bins have higher mapped reads in their originating site, which supports the quality of binning and mapping. This is a positive indication that the binning process was successful in capturing distinct microbial populations.
- The strikingly higher abundance of `D3_bin10` in D3 (compared to D1) suggests it may represent a microbial population or genomic feature unique or more abundant in that site. This could be due to specific environmental conditions or ecological niches present in D3.
- Bins with similar mapped read counts across both samples might indicate shared or ubiquitous populations. These bins could represent microbial communities that are common to both environments, suggesting a degree of overlap in the microbial composition.
### Bar Plot – Number of MAGs per Phylum

This plot counts how many MAGs (metagenome-assembled genomes) belong to each bacterial phylum:

![image](https://github.com/user-attachments/assets/5c58b806-9c05-45ee-ad9c-7e86ac928605)


We used GTDB-Tk to classify high-quality MAGs from sites D1 and D3. Most genomes belonged to the phyla **Actinomycetota** and **Planctomycetota**. Specifically, three bins (D1_bin14, D1_bin2, and D1_bin24) were classified under **Actinomycetota**, while two bins (D1_bin4 and D3_bin32) were classified under **Planctomycetota**. Notably, several bins, such as **D3_bin10** and **D3_bin18**, had no close genome references, indicating potential taxonomic novelty. In contrast, **D1_bin2** and **D1_bin24** showed high ANI values (>97%) to known genomes, suggesting close taxonomic placement. The ANI values for these bins were 98.0% and 97.89%, respectively, indicating a high degree of similarity to their closest reference genomes. These results highlight the diverse taxonomic composition of the sampled sites and the presence of potentially novel microbial lineages.

### Scatter Plot – ANI vs. MSA Percent

This shows how closely each MAG matches known genomes (ANI) versus how much of the genome was aligned (MSA %)

![image](https://github.com/user-attachments/assets/693efb4d-0f1f-4401-8352-3b6e1d2f8198)

ANI (Average Nucleotide Identity) reflects similarity to the closest reference genome (higher = more similar).

MSA Percent is a proxy for how much of the genome was confidently aligned to reference markers.

Here, each point represents a bin, with the x-axis showing the ANI percentage and the y-axis showing the MSA percent. The color and shape of each point indicate the phylum to which the bin belongs, as well as the specific bin identifier. From the plot, we can see that most bins have high ANI values, indicating a close genetic relationship to known reference genomes. The MSA percent varies among the bins, reflecting differences in genome completeness and assembly quality. Notably, some bins like D3_bin10 and D3_bin18 have lower MSA percentages, which might be due to their potential taxonomic novelty and lack of close matches to known genomes. In contrast, bins such as D1_bin2 and D1_bin24 show high ANI and MSA values, suggesting they are closely related to known genomes and have high-quality assemblies. It confirms the phylogenetic resolution and confidence in the MAGs : MAGs in the top-right (high ANI and high MSA%) are the most trustworthy for downstream analysis.

### Relative Evolutionary Divergence (RED)

The graph shows the Relative Evolutionary Divergence (RED) values grouped by phylum for the quality bins, which gives an idea of how evolutionarily diverged each bin is.

![image](https://github.com/user-attachments/assets/88f84bfc-8e6b-4577-b610-5dcbf963d009)

Actinomycetota (D1_bin14) has the highest RED value at around 0.983, meaning it’s one of the most diverged lineages in the set and, according to GTDB, this usually places it close to genus or species-level nodes in the evolutionary tree. Bins from Nitrospinota, Pseudomonadota, and Marinisomatota (all from D3) have moderate RED values between about 0.90 and 0.94, indicating they are less diverged and might represent earlier branching or more conserved taxa. Some bins like D1_bin2 and D1_bin24 don’t have RED values, probably because they were only classified up to a higher taxonomic level such as domain or phylum, which happens when GTDB-Tk confidence is low. In general, higher RED values suggest more recent diversification or finer taxonomic resolution, while lower values usually correspond to older, more basal lineages or groups that haven’t diverged enough to be classified in detail.

### Functional Annotation - Prokka

![image](https://github.com/user-attachments/assets/27a634f9-622b-4cd6-85f7-87dcced82af3)

From the three separate bar plots showing CDS, tRNA, and rRNA counts across the genome bins, we can see some interesting differences between the samples. The CDS counts (which represent coding sequences) vary quite a bit, with bins like **D1_bin4** and **D3_bin32** having the highest numbers, indicating they might contain more genes or larger genomes. The tRNA counts are somewhat more consistent across bins but still show some variation — bins from the **D3** group tend to have slightly higher tRNA counts. For rRNA, the counts are generally low, which is expected since rRNAs are fewer in number but essential for protein synthesis. Having separate y-axis scales for each feature helps highlight these differences clearly without one feature overshadowing the others. Overall, this suggests differences in genome complexity and potentially functional capacity between the bins from different environmental samples.


# Top 10 Genes in Oxic Condition

| Gene  | Condition | MappedReads |
|-------|-----------|-------------|
| atpB  | Oxic      | 9619        |
| pth   | Oxic      | 9619        |
| guaB  | Oxic      | 9619        |
| argG  | Oxic      | 9619        |
| guaA  | Oxic      | 9619        |
| truB  | Oxic      | 9619        |
| truA  | Oxic      | 9619        |
| hisD  | Oxic      | 9619        |
| metK  | Oxic      | 9619        |
| pyrG  | Oxic      | 9619        |

![image](https://github.com/user-attachments/assets/9b713abd-b163-46f5-b4e7-97fb0462d6b1)

# Top 10 Genes in Hypoxic Condition

| Gene  | Condition | MappedReads |
|-------|-----------|-------------|
| argG  | Hypoxic   | 13957       |
| metK  | Hypoxic   | 13957       |
| pyrG  | Hypoxic   | 13957       |
| pth   | Hypoxic   | 13957       |
| btuD_1| Hypoxic   | 13957       |
| btuD_2| Hypoxic   | 13957       |
| hisD  | Hypoxic   | 13957       |
| guaA  | Hypoxic   | 13957       |
| miaB  | Hypoxic   | 13957       |
| atpB  | Hypoxic   | 13957       |

![image](https://github.com/user-attachments/assets/9669fc1a-51da-4a53-a6c4-6b299cc68093)

---
The barplot visualizes the top 10 key functional genes ranked by their mapped read counts in the two different environmental conditions: oxic and hypoxic. Each bar represents the relative abundance of gene transcripts, reflecting the activity level of these genes in microbial communities exposed to oxygen-rich versus oxygen-poor environments. The similar heights of the bars for many genes across both conditions suggest a core set of essential genes that remain active regardless of oxygen availability. Meanwhile, differences in some gene abundances hint at specialized adaptations or metabolic shifts related to oxygen levels.

I infer that microorganisms adapt to their environment by altering gene expression to optimize survival and growth. In oxic conditions, genes involved in ATP synthesis (*atpB*), amino acid synthesis (*argG*, *hisD*), and nucleotide metabolism (*pyrG*, *metK*) maintain high activity, supporting cellular energy and biosynthesis. Under hypoxic conditions, while many of these core genes remain highly expressed, the increased expression of genes like *btuD* (part of vitamin B12 transport) and *miaB* (involved in tRNA modification) may reflect metabolic adjustments to limited oxygen availability.

##  Concluding remarks:

### Implications for Downstream Analysis

Assemblies with higher N50 and fewer contigs generally produce more reliable genome bins, because longer contigs reduce the chance of graph-based mis‐binning and chimeric joins. This means that D3 bins—showing higher contiguity—will likely yield cleaner, more complete MAGs when run through MetaBAT2 and CheckM. Likewise, strong assembly metrics improve taxonomic assignments in GTDB-Tk (fewer gaps and ambiguities) and lead to more comprehensive enzyme and gene calls in Prokka. In contrast, highly fragmented assemblies can split genes across contigs, causing underestimates of metabolic pathways and potentially missing low‐abundance functions.

### Limitations

It’s worth noting that even the best assemblies can have gaps in low-coverage regions or misassemblies due to strain variation. These assembly errors could lead to incomplete bins or split genes, which in turn might slightly skew taxonomic assignments or miss rare functional genes. In future work, deeper sequencing or hybrid (short + long read) assemblies could help fill these gaps.

### Conclusion

Overall, the pipeline I used produced high-quality MAGs—especially from the D3 (hypoxic) samples, which showed better contiguity and bin completeness. These results provide a guide for which bins one might focus on for metabolic reconstruction and ecological interpretation. Next steps could include integrating expression data and testing for key functional pathways in these communities.The combination of genome binning, functional annotation with Prokka, and gene expression quantification using HTSeq provided me a powerful framework to understand microbial community functions.  By linking key functional genes identified by Prokka with their expression profiles under oxic and hypoxic conditions, my project gave valuable insights into the adaptive strategies of different microbial populations.




