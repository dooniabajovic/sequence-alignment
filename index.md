---
title: Sequence Alignment 
layout: home
nav_order: 1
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


---
title: Pairwise sequence alignment 
layout: home
nav_order: 2
---

# Unit 2: Pairwise sequence alignment

**Learning objectives** 

- Explain scoring schemes: match, mismatch and gap penalties   
- Explore a dynamic programming matrix and traceback alignments for both local and global alignment   
- Decide when to use global versus local alignment 

## Unit 2.1. How does sequence alignment utilize dynamic programming? 

The main idea of dynamic programming is to break a large problem into smaller subproblems, solve each one once, and reuse the stored answers. This suits sequence alignment well. The two sequences may be very long, so dynamic programming works through them one position at a time, base by base, and at each step uses the results already calculated for the earlier positions.

In practice, a **scoring matrix** is created with one sequence along the X-axis and the other along the Y-axis. Each cell holds the best score for aligning the sequence up to that point. Three scoring parameters are needed, for both global and local alignment:

* **Match:** the value assigned when the two bases being compared are the same.  
* **Mismatch:** the value assigned when the two bases being compared are different.  
* **Gap penalty:** the value assigned when a gap is inserted.

All three can be adjusted depending on the data and how conservative the analysis should be. For example, consider the following when choosing a gap penalty.

**Use a stronger (more negative) gap penalty when:**

* the sequences are closely related, for example human to human, looking for point mutations;  
* few insertions or deletions are expected;  
* you want to discourage excessive gaps.

**Use a weaker gap penalty when:**

* the sequences have diverged over a long evolutionary time, for example comparing a human with a bird;  
* insertions and deletions are expected;  
* sequences have different lengths.

## Unit 2.2. Global Sequence Alignment

Global sequence alignment takes two sequences and attempts to align them from end to end. The most common algorithm for global alignment is the Needleman-Wunsch algorithm. Below is an example of how we would employ dynamic programming to align 2 sequences of 8 characters in length using the Needleman-Wunsch algorithm. 

We need to decide the scoring parameters for 3 properties:  

1. Match \- The value we assign when the two base pairs in comparison match. In the case below we use \+1   
2. Mismatch: \-1   
3. Gap penalty: \-1 

**Step 1: Build the matrix.** Construct a two-dimensional matrix with sequence 1 along the top and sequence 2 down the side, one base per column and row, plus an extra first row and column. Label the positions of sequence 1 as i and the positions of sequence 2 as j.

**Step 2: Initialize the first row and column.** These cells hold accumulating gap penalties: 0, \-1, \-2, \-3, and so on, decreasing from left to right and from top to bottom. This is because aligning the first *n* bases of one sequence against nothing requires *n* gaps, each costing the gap penalty. A gap represents an insertion or deletion, which is an evolutionary change and should carry a cost. We want the alignment with the best overall score, not one that uses unlimited free gaps.

![NW 1](assets/NW_1.png)

**Step 3: Fill in the first cell.** Compare the first base of sequence 1 with the first base of sequence 2 (A and A). Each cell takes the **maximum** of three candidate scores:

* **Diagonal:** the score in the diagonal cell plus the match or mismatch score.  
* **Up:** the score in the cell above plus the gap penalty.  
* **Left:** the score in the cell to the left plus the gap penalty.

For A and A, which is a match:

* Diagonal: 0 \+ 1 \= 1  
* Up: \-1 \+ (-1) \= \-2  
* Left: \-1 \+ (-1) \= \-2

The best score is 1, so we enter 1\.


<img src="assets/NW_2.png" alt="nw_2" width="300"/>

**Step 4: Continue across the row.** For the next cell, T and A are a mismatch, so the diagonal candidate uses the mismatch score of \-1:

* Diagonal: \-1 \+ (-1) \= \-2  
* Up: \-2 \+ (-1) \= \-3  
* Left: 1 \+ (-1) \= 0

The best score is 0, so we enter 0\.

<img src="assets/NW_3.png" alt="nw_3" width="300"/>

**Step 5: Complete the matrix.** Continue from left to right and top to bottom using the same rule. The finished matrix is shown below.

![NW 4](assets/NW_4.png)

**Step 6: Trace back.** The alignment is found by following the path back from the bottom-right cell to the top-left cell, always moving to the cell that the score came from. The path is highlighted below.

![NW 5](assets/NW_5.png)

In the last cell, the final bases are G and G, which match, and the cell holds 6\. We check where the 6 came from:

* Diagonal: 5 \+ 1 \= 6  
* Up: 4 \+ (-1) \= 3  
* Left: 4 \+ (-1) \= 3

The score came from the diagonal cell (5), so we draw an arrow to it and continue from there. A **diagonal step** lines up two bases. A **horizontal or vertical step** means that one sequence has a gap at that position. In this example the path includes a horizontal step between A and T, which tells us a gap occurs here.

<img src="assets/NW_6.png" alt="nw_6" width="300"/>

To see a gap in the traceback, look at the point where the optimal score comes from the cell beside it rather than the diagonal cell. Before and after the gap, the path continues to follow the optimal route.

<img src="assets/NW_7.png" alt="nw_7" width="300"/>

The final global alignment is shown below.

<img src="assets/NW_8.png" alt="nw_8" width="300"/>
 

## Unit 2.3. Local Sequence Alignment

Local alignment finds the best-scoring matching region between two sequences and ignores poorly matching ends. The most common algorithm is Smith-Waterman (Smith & Waterman, 1981). The example below uses these scoring parameters:

* **Match:** \+1  
* **Mismatch:** \-1  
* **Gap penalty:** \-2

A stronger gap penalty is used here to make gaps more costly than mismatches, which favors regions that match without gaps. Because this example uses a different gap penalty from the global example, the two scores cannot be compared directly.

**Step 1: Build and initialize the matrix.** Build the matrix as before, with sequence 1 along the X-axis and sequence 2 along the Y-axis. This is where Smith-Waterman differs from Needleman-Wunsch: the first row and column are initialized with **0**, not with accumulating gap penalties, because an alignment is allowed to start anywhere.

![SW 1](assets/SW_1.png)

**Step 2: Fill in the cells.** The first cell, A and A, is a match, so the diagonal candidate is 0 \+ 1 \= 1\. The up and left candidates are lower, so we enter 1\.

<img src="assets/SW_2.png" alt="sw_2" width="300"/>
 

For the next cell, T and G are a mismatch, so the diagonal candidate uses the mismatch score of \-1, and the other two candidates use the gap penalty of \-2. Here is the second difference from global alignment: if the best of the candidates is negative, we enter **0** instead of the negative value. A local alignment matrix therefore contains only 0 and positive values. 

<img src="assets/SW_3.png" alt="sw_3" width="300"/>
 

Following this logic, we fill the whole matrix.

![SW 4](assets/SW_4.png) 
**Step 3\. Trace back.** The alignment is found by following the path back from the bottom-right cell to the top-left cell, always moving to the cell that the score came from. The path is highlighted below.

![SW 5](assets/SW_5.png)

The traceback starts at the **highest-scoring cell**, which in this example is the last cell, and follows the optimal path back until it reaches a cell with a score of 0\. From the last cell, the best score comes from the diagonal cell, where 5 \+ 1 \= 6\. We continue up the matrix in the same way.

<img src="assets/SW_6.png" alt="sw_6" width="300"/>
 

At the mismatch between A and T, the score we would assign is \-1 added to the diagonal score, but the best value we can enter is 0\. A 0 marks the point where the alignment stops, so the local alignment ends here. In this example the traceback stops at index i2, j1. The local alignment is shorter than the global alignment because it leaves out the poorly matching region.

<img src="assets/SW_7.png" alt="sw_7" width="300"/>
 

The final local alignment is shown below.

<img src="assets/SW_8.png" alt="sw_8" width="300"/>
 

**Needleman-Wunsch versus Smith-Waterman at a glance**

| Feature | Needleman-Wunsch | Smith-Waterman |
| :---- | :---- | :---- |
| Type | Global | Local |
| Question answered | How well do these two sequences match overall? | What is the best matching region shared by them? |
| Initialization | Accumulating gap penalties | Zeros |
| Negative scores | Allowed anywhere | Reset to 0 |
| Score is read from | Bottom-right cell | Highest cell in the matrix |
| Traceback | Corner to corner | From the best cell until a 0 |
| Time | O(mn) | O(mn) |
| Memory | O(mn) | O(mn) |
| Scoring requirement | None special | Expected score of a random pair must be negative, otherwise alignments grow to cover everything |

## Unit 2.4. Global Vs Local. When to use which? 

As we can see from our dynamic programming that our final alignments differ quite significantly between the two algorithms, so when to use which? Below is a comparison view of when we would use which, and why. 

|  | Global (Needleman-Wunsch) | Local (Smith-Waterman)  |
| :---- | :---- | :---- |
| Sequence are similar and the whole length are of similar size | X  |  |
| Only part of the sequences are expected to match |  | X |
| You are searching for any region of similarity  |  | X |
| You don't know much about the data and want to choose the safer algorithm  |  | X |
| Comparing genes between two related species. Primate vs Human.  | X |  |
| Comparing conserved regions of the genome. Human vs Human. |  | X |

**Check your understanding (Unit 2\)**

- For both local and global alignment, take the blank matrices and fill them in with a gap penalty of your choice. How would the output of the local alignment change if the gap penalty were \-1?  
- You are comparing a mother's and a daughter's DNA sample to see whether a mutation is present in one but not the other. Which algorithm is better suited, and why?

---
title: Real-World Sequence Aligners 
layout: home
nav_order: 2
---


# Unit 3: Real-World Sequence Aligners

**Learning objectives**

* Introduction to two common real-world aligners which use local and global alignment   
* Explain how aligners work in practice with seed and extend  

### 3.1 Introduction to Bowtie2 and BWA-MEM 

BWA-MEM and Bowtie2 are two of the most widely used aligners for mapping short sequencing reads to a reference genome. Both are fast because both avoid running full dynamic programming over the whole genome. They use an index of the reference to find candidate locations quickly, then use a Smith-Waterman or Needleman-Wunsch-style alignment to score each candidate. The main differences are in how they treat the ends of reads, how well they handle longer reads and split reads, and what they were designed for.

In our previous unit we went through how dynamic programming breaks down the enormous tasks sequence alignment has. However, in the real world with thousands of sequences this is complex, and computationally expensive. Dynamic programming is too slow for large databases or genomes, so the two tools we will look at for real world examples use **seed and extend**:

1. **Seed:** quickly find short exact (or near-exact) matches between the query and the reference using an index.   
2. **Extend:** at each candidate location, run a *banded or SIMD-accelerated Smith-Waterman or Needleman-Wunsch-style alignment* to score and finalize the alignment.(Farrar, 2007\)


**BWA-MEM in brief**

BWA-MEM is considered a local alignment extending the Smith-Waterman algorithm (Li, 2013). 

Its main features are:

* **Read length.** It is designed for reads from about 70 bp up to about a megabase.   
* **Default scoring.** Match \+1, mismatch \-4, gap open 6 and gap extension 1, so a gap of length k costs 6 \+ k (Li, 2013).  
* **Paired-end handling.** It infers the insert-size distribution from a batch of reads and can use Smith-Waterman to rescue a mate that was not found by seeding (Li, 2013).  
* **Typical use.** Whole-genome and exome sequencing and variant calling, where accurate handling of mismatches, indels and clipped ends matters.

**Bowtie2 in brief**

Bowtie2 combines an FM-index with SIMD-accelerated dynamic programming to align reads quickly while using little memory (Langmead & Salzberg, 2012). This is considered an **end-to-end** alignment, such that every base of the read is part of the alignment. 

Its main features are:

* **Two modes.** End-to-end (the default) and local. In end-to-end mode the match bonus is 0 and mismatches are penalized, with a lower penalty for bases of lower quality. In local mode the match bonus is 2 (Langmead, 2012).  
* **Sensitivity presets.** Settings from `--very-fast` to `--very-sensitive` (with `--sensitive` as the default) trade speed against thoroughness (Langmead, 2012).  
* **No upper limit on read length**, although it was designed with short reads in mind

## 3.2 Which should you use?

* **Choose BWA-MEM** when reads may contain clipped ends or adapters, when reads are 70 bp or longer, when you want to detect structural variants, or when you are following a standard variant-calling workflow.  
* **Choose Bowtie2** when reads are short and clean and should match along their entire length, or when you want a lightweight, fast aligner with adjustable sensitivity.  
* **If unsure,** check the documentation for the downstream tool you plan to use, because many pipelines specify the aligner they were validated with. Whichever you use, report the tool, version and parameters.

- 
