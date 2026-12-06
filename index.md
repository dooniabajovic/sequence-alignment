---
title: Introduction to Sequence Alignment and Why it Matters 
layout: home
nav_order: 2
---

# Sequence Alignment: From Central Dogma to Real-World Pipelines

### Overview 

**Audience:** This RLO is tailored to students in the Masters of Computer Science at Athabasca University who are planning on a Bioinformatics focus area path. It is also suitable for anyone interested in the algorithms that power sequence alignment and in how alignment is used in practice.

**Overall learning outcomes:** After completing this RLO a learner can: 

1. Explain why comparing biological sequences is important for determining function and variation, and describe where sequence alignment fits within the central dogma of molecular biology.  
2. Describe and compute the Needleman-Wunsch (global) and Smith-Waterman (local) algorithms, and decide when to use each.  
3. Explain how these algorithms are used in bioinformatics pipelines.

# Unit 1: Introduction to Sequence Alignment and Why it Matters

**Learning objectives** 

- State the central dogma of molecular biology   
- Define sequence alignment, homology, identity, similarity and gap   
- Give real world examples of alignment 

## 1.1 The Central Dogma of Molecular Biology 

Nearly every cell in the human body contains DNA, a molecule that stores hereditary information. DNA is written in an alphabet of four bases: adenine (A), thymine (T), guanine (G) and cytosine (C). Each base is attached to a sugar and a phosphate group to form a unit called a nucleotide. One complete set of human chromosomes contains about 3.1 billion base pairs (Nurk et al., 2022). Because we inherit one set from each parent, most cells hold two sets, packaged into 46 chromosomes arranged in 23 pairs: one chromosome of each pair from our mother and one from our father.

DNA forms a double helix: two strands, each carrying a sequence of bases, held together by hydrogen bonds between complementary bases. The pairing is specific. Adenine pairs only with thymine, and guanine pairs only with cytosine. A base together with its partner on the opposite strand is called a base pair.

The central dogma of molecular biology was first presented by Francis Crick in 1958 (Crick, 1958\) and restated in 1970 (Crick, 1970). Its core idea is that sequence information flows from DNA to RNA to protein: DNA is replicated into DNA, transcribed into RNA, and RNA is translated into protein. Figure 1 shows the central dogma at a high level.

<video controls playsinline preload="metadata" width="720">
  <source src="assets/RLO-final.mp4" type="video/mp4">
  Your browser doesn't support embedded video.
  <a href="assets/RLO-final.mp4">Download the video</a>
</video>

## Transcription 

Genes are stretches of DNA that are transcribed into RNA. In humans, most genes are split into **exons** and **introns**. Exons are the segments that are kept in the final RNA message and, in protein-coding genes, carry the information used to build the protein. Introns lie between the exons and are removed.

To begin transcription, the two DNA strands separate locally at the gene. One strand, the **template strand**, is read. The other, the **non-template (coding) strand**, is not read for that gene. The enzyme RNA polymerase reads the template strand and builds a complementary RNA molecule. RNA also uses base pairing, with one difference: RNA contains uracil (U) in place of thymine. Guanine still pairs with cytosine, and adenine in the template pairs with uracil in the RNA.

The first product is **pre-mRNA**, which contains both exons and introns. During **splicing**, the introns are removed and the exons are joined, producing **mature mRNA**.

## Translation 

Translation takes place at the ribosome, which reads the mature mRNA in groups of three bases called **codons**. Each codon specifies an amino acid or a signal to stop. Translation begins at a start codon, AUG, which codes for methionine. The ribosome then adds amino acids one after another until it reaches one of three stop codons (UAA, UAG or UGA). Stop codons code for no amino acid and end the process. The resulting chain of amino acids, called a polypeptide, then folds into a functional protein.

## 1.2 Why is sequence alignment important?

A sequence alignment arranges sequences so that similar regions line up. In this RLO we focus on pairwise alignment, which compares two sequences; multiple sequence alignment compares three or more. When two sequences do not match perfectly, gaps are inserted to represent insertions or deletions that occurred during evolution or that distinguish individuals.

The example below shows an alignment between two species, a human and a chimpanzee. The two genomes are very similar: depending on how the comparison is measured, roughly 96 to 99 percent of the sequence is identical (Chimpanzee Sequencing and Analysis Consortium, 2005). What separates us are differences such as substitutions, insertions and deletions, some of which change how proteins work and many of which change when and where genes are switched on. There is far more to the differences between species than this, but the example shows what alignment is used for in practice.

*Example at the DNA level between species (human and chimpanzee mitochondrial DNA; source: BLAST, Pan troglodytes mitochondrion EU095335.1):*

![Alignment of two sequences](assets/seq_alignment.png)

Sequence alignment helps researchers identify regions of similarity and, just as importantly, regions of difference. Two important uses are tracing ancestry, to infer evolutionary relationships between species, and finding genetic differences that are linked to disease.

Understanding why alignment matters will help you decide which algorithm to use. Different questions call for different methods, and choosing the right one affects the quality and accuracy of the result.

**A real-world example.** Suppose a patient's grandmother had breast cancer. Sequencing the patient's *BRCA1* gene can help clinicians understand the patient's inherited risk. In practice, the patient provides a blood sample, and a targeted panel sequences the DNA at the *BRCA1* gene. The resulting sequence reads are then aligned to a **reference genome**. A standard human reference such as GRCh38 (also called hg38) is widely used so that results can be compared between laboratories. It is a composite assembled from the DNA of several individuals, and newer references, such as the complete T2T-CHM13 genome, are also available (Nurk et al., 2022). Once the patient's sequence is aligned, differences between the patient and the reference become visible. Some of these differences, called variants, are linked to disease. This is why alignment matters: it helps practitioners understand a patient's health and risks and can lead to earlier treatment and better outcomes.

We now look at the two most common alignment algorithms: global and local alignment.

**To Summarize:** 

- **Replication:** DNA is copied to DNA.   
- **Transcription:** DNA is transcribed into RNA, with uracil (U) replacing thymine (T)   
- **Splicing:** Introns are removed and exons are joined.   
- **Translation:** The mRNA is read in codons from the starting 3-letter codon (AUG) through to a stop codon, to build a protein.   
- Insertions, deletions and mutations in DNA can affect the structure and function of a protein. Our shared ancestry keeps us similar to other species, while insertions, deletions and other differences set us apart.  
- Sequence alignment shows where genomes differ. With an understanding of the central dogma, we can better judge how those differences affect important regions.

Check your understanding (Unit 1\) 

1. In which direction does information flow in the standard central dogma?  
2. Why is the central dogma important in sequence alignment?   
3. What does a gap in an alignment represent?
