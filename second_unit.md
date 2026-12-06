---
title: Unit 2 
layout: home
nav_order: 3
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

- Below is a blank matrix pdf file, open it and fill it in with local or global alignment and a match, mismatch and gap penalty of your choice. How would the output of the local alignment change if the gap penalty were \-1?  
- You are comparing a mother's and a daughter's DNA sample to see whether a mutation is present in one but not the other. Which algorithm is better suited, and why?

[Download the PDF](/assets/blank.pdf)

