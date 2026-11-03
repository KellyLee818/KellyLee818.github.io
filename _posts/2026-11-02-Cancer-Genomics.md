## Cancer Genomics and Mutations in Tumors

As stated by Vogelstein in his paper _"Cancer Genome Landscapes,"_ prior to genomic sequencing, it was only possible to target a handful of suspected cancer genes at a time. This changed when NGS, next-generation sequencing allowed scientists to sequence entire exomes and genomes of tumors at base-pair resolution. This allowed them to be compared directly against a patient's normal germline DNA. According to Vogelstein, the genomic landscape of humans could be described as mountains and hills: genes that are mutated in a high percentage of tumors across various cancer types (like the TP53 tumor), and genes that are mutated only infrequently in individual tumors. In this blog, I will be discussing what cancer genomics is and Vogelstein's paper.

### What is Cancer Genomics and How Are Tumors Sequenced?

Prior to the use of high-throughput genomic sequencing, tumors were characterized by where they appeared in the body. However, after oncology shifted toward the molecular understanding of genes, scientist were able to look directly at how spelling changes in DNA triggered tumor formation. 

When sequencing a tumor, scientists process DNA samples from both the tumor and healthy tissue (such as blood or saliva) and run them through advanced bioinformatics pipelines. By aligning these sequences against the reference human genome, researchers perform variant calling to identify various genetic alterations. These alterations include:

   **Single-Base Substitutions (SBS)**: Swaps of a single nucleotide letter, which make up about 95% of mutations in many solid tumors.
   
   **Insertions and Deletions (Indels)**: Small segments of DNA added or removed.
   
   **Structural and Copy Number Variations (CNVs)**: Large-scale alterations where entire chromosomal segments are deleted, amplified, inverted, or translocated.

Through these studies, researchers have found that the total mutation load varies wildly. Tumors exposed to strong external mutagens—such as lung cancers linked to tobacco smoke or melanomas caused by ultraviolet radiation—feature vastly higher mutation counts than pediatric or blood cancers.   

### SNPs

But how do the alterations in the code of DNA actually create malignant cancers? This is derived back to the different types of SNPs, or single nucleotide polymorphism, which are a variation at a single position in the DNA sequence among different individuals. As we learned previously, humans share about 99.9% of their DNA, and it is actually SNPs that account for normal human diversity. There are multiple different types of SNPs, including germline (variants found in a patient's normal, healthy tissue samples), somatic variants (which appear exclusively in the tumor genome when compared against the patient's matched normal DNA), synonymous coding SNPs (which leave the resulting amino acid unchanged), and nonsynonymous coding SNPs (which cause a missense change to a different amino acid or a nonsense change that introduces a premature STOP codon).

### Mutations

When these SNPs are sequenced, they will then reveal mutations. However, while the connotation of the word "mutation" is largely negative, scientists have found that most of these mutations are passenger mutations, meaning that they are alterations that occurred during cell division but provide no selective growth advantage. As a result, the vast majority of mutations are harmless. However, of the mutations that are negative, these are known as driver genes carrying driver mutations. These specific genetic alterations confer a selective growth advantage, pushing a cell to multiply faster and survive longer than its peers. According to Vogelstein et al., a typical human tumor contains only 2 to 8 driver mutations accumulated sequentially over decades, and science has identified roughly 140 driver genes across human cancers.

#### Oncogenes
When driver mutations hit specific categories of genes, they alter cellular control systems in dramatic ways. Oncogenes act as the accelerator pedals of cellular behavior. Normally, they start out as healthy proto-oncogenes that regulate standard cell growth and division. However, when altered by mutations, point changes, or gene amplifications (such as PIK3CA or IDH1), they become permanently hyperactive. This commands the cell to divide relentlessly and resist programmed cell death. Mutations also have the tendency to delete or inactivate tumor suppressor genes which are responsible for preventing damaged cells from multiplying. 

Despite the high variability of individual tumors and the thousands of distinct mutations discovered, Vogelstein et al. demonstrated that these diverse alterations converge onto a predictable set of mechanisms. The ~140 recognized driver genes generally feed into just 12 core signaling pathways, which govern three fundamental cellular processes:   

**Cell Fate**: Deciding whether a cell should divide, differentiate, or remain specialized.   

**Cell Survival**: Managing cellular stress and avoiding apoptosis.   

**Genome Maintenance**: Surveillance and repair systems that prevent catastrophic genomic instability.   
