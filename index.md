---
title: Unit 1
layout: home
---

## Sequence Alignment: From Central Dogma to Real-World Pipelines

# Overview 

Audience: This RLO is tailored to students in the Masters of Computer Science at Athabasca University who are planning on a Bioinformatics focus area path, however, it is suited for all who are interested in algorithms which power sequence alignment and real world application of sequence alignment. 

**Overall learning outcomes:** After completing this RLO a learner can: 
- Explaining why comparing biological sequences is important in determining function and variation and understand how sequence alignment places within the central dogma of molecular biology
- Describe and computer Needleman-Wunsch (Global) and Smith-Waterman (local) algorithms and when to use which. 
Understand how these algorithms are used in bioinformatics pipelines.
- Understand how these algorithms are used in bioinformatics pipelines. 

## Unit 1: Introduction to Sequence Alignment and Why it Matters

# 1.1 The Central Dogma of Molecular Biology 

Every cell in the human body has a molecule called DNA, which stores hereditary information. It is written by four base pairs: adenine (A), thymine (T), guanine (G) and cytosine (C) . DNA is a sequence of around 3.1 billion base pairs (Nurk et al, 2022) and is separated into 46 chromosomes, arranged in 23 pairs, one from mom and one from dad! DNA forms a double helix: two strands each with bases, which are held together by hydrogen bonds and a complementary base. These complementary base pairs are specific, adenine can only pair with thymine and guanine only with cytosine. 

The central dogma of molecular biology was first presented by Francis Crick in 1958 (Crick, 2958), the core idea being: Sequence information flows between DNA to RNA to protein. DNA is replicated into DNA, it is then transcribed into RNA and RNA is translated into proteins. Figure 1 breaks down the central dogma at a high level. 

** Transcription **

Genes are stretches of DNA that are transcribed into RNA, these genes are split into exons and introns, with exons being the final segment used in transcription, they are the building blocks of what will eventually become proteins. First step in the transcription process is the DNA being copied, there are two strands, the template and non template strand. The template strand is used for transcription. RNA polymerase, an enzyme, reads the template strand and creates an RNA molecule. As is the case with DNA, the RNA has pairings; guanine and cytosine still pair together, however, thymine becomes uracil (U) and pairs with adenine. This then becomes pre-mRNA, which undergoes splicing and here the introns are spliced out leaving only exons becoming mature mRNA. 

** Translation ** 

Translation is the second step in the process, this takes the mature RNA and begins to reach each base pair as three-letter codons, which specify an amino acid. There is a start sequence within the mature mRNA, AUG, which begins the process of creating a peptide which eventually becomes a protein, and three sets of stop codons (UAA, UAG or UGA) which tell the translation process to stop, which create the final peptide sequence. This sequence of amino acids, then undergoes a folding process and becomes the final protein. 


** To summarize ** 
Replication: DNA is copied to DNA. 
Transcription: DNA is transcribed into RNA, with uracil (U) replacing thymine (T) 
Splicing: Introns are removed and exons are joined. 
Translation: The mRNA is read in codons from the starting 3-letter codon (AUG) through to a stop codon, to build a protein. 



