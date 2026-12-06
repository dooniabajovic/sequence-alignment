
---
title: Real-World Sequence Aligners 
layout: home
nav_order: 3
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
