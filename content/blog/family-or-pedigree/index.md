---
title: "Family or Pedigree? Allocating Related Lines in Sparse and P-rep Multi-Environment Trials"
date: "2026-11-23"
summary: "When seed only covers some locations, which related lines should go where? We use a pre-registered simulation benchmark to see how much family and pedigree information really help."
tags: ["Experimental design", "Plant breeding", "Mixed models"]
cover: "figures/preview-2026-12.png"
coverAlt: "Headline: 1 in 5 families missed a location under classical allocation. One family's plots sit at only two of four locations under classical allocation and at all four under family-aware allocation"
code: "https://github.com/DidierMurilloF/METFamilyAllocationBlog"
---

## Introduction

Multi-environment trials are how breeders find out which lines hold up across locations. Seed is the catch. Early in a program there is often only enough seed to plant each new line at some of the locations, so the trial becomes sparse: we see every line somewhere, but no line everywhere. A multi-environment model fills the gaps by borrowing information across locations and, if we give it a relationship matrix, across relatives. A close cousin is the multi-location partially replicated (p-rep) trial, where we plant every line at every location and each line gets a second plot at only some of them.

In both designs someone has to decide which line goes where. Most design software, FielDHub included (Murillo et al. 2021), treats the lines as anonymous treatments and picks an allocation that is efficient in the classical block-design sense. That allocation has no idea that lines 1 to 9 are full sibs. By chance, it can send most of one family to the same two locations and leave the other two without any of them.

So does it pay to tell the allocation about families? In this article we use a pre-registered simulation benchmark to answer three questions:

1. Does family or pedigree information change how relatives are spread across locations?
2. Does a full pedigree add anything beyond simple family information?
3. Does a better spread of relatives lead to more precise predictions, and is the answer different for sparse and p-rep trials?

We only look at which lines go to which locations; plot layout within a field is a separate problem. All outcomes are model-based expectations from simulated programs, so we cannot speak to realized accuracy, selection response or yield.

## The problem with ordinary allocation

A classical allocation, such as `blocksdesign::blocks()` (Edmondson 2020) or FielDHub's own block engine, treats locations as blocks and searches for the design with the best D-criterion. The problem is that the criterion depends on the pattern of location profiles and ignores which line receives which profile. If line 1 goes to locations {1, 2} and line 7 to {3, 4}, swapping them gives exactly the same efficiency. Bueno Filho and Gilmour (2003) made the general point years ago: once treatments are related, that choice matters. Classical allocation leaves it to chance.

A small example makes this concrete. Take 12 inbred lines in four full-sib families of three (A to D). Families A and B share a parent, and so do C and D. Each line can go to two of the four locations. The two allocations in Figure 1 use exactly the same six location pairs, twice each. The only difference is which line gets which pair.

![Two heatmaps of 12 related lines by four locations, a family-blind and a family-aware allocation with the same classical efficiency](figures/fig-01.png)

**Figure 1.** Two allocations of 12 related lines (families A–D, with rules between families) to two of four locations. Both use the same six location pairs twice each. On the left, every family misses one location (A misses L4, B misses L2, C and D miss L1; orange cells). On the right, every family has a tested line at every location. PEV is the model-based prediction error variance of an untested line at a location, here with h² = 0.2, a between-location genetic correlation of 0.3 and a prior variance of 2.

To the classical criterion these two allocations are identical: both have a D-efficiency of 0.8953. To a breeder they are not. On the left, 12 of the 24 untested cells belong to a line with no full sib tested at that location. On the right, 0 do.

So how much better is the right-hand allocation at predicting the untested cells? Less than you might expect. Even in this extreme contrast, the mean prediction error variance (PEV) of the untested cells drops by only 2.1% at a heritability of 0.2 and 4.2% at 0.5 (both with a genetic correlation of 0.3 between locations). The model predicts an untested cell mostly from the same line's own plots at its other locations, and every allocation provides those. Relatives at the missing location help, but heritability, the relationship coefficient and genotype-by-location interaction all dilute what they contribute. Keep this pattern in mind, because the full benchmark repeats it: the relationship scores move a lot, and precision moves a little.

## Six ways to allocate

We compared six allocation methods that use more and more relationship information:

- Balanced random allocation and classical (D-optimal) allocation, which use none.
- Family round-robin, which uses only a full-sib family label. It deals each family's lines across the locations like a deck of cards, with no search. Of the six methods, it is the closest to a simple `FAMILY` column in an input file. Because it builds its own location profiles, its classical efficiency can be slightly lower (D-efficiency 0.986 against 0.988 in the example of Figure 2).
- Parent-name family, which uses the female and male parent of each line. That lets it see half-sib families that share a parent. It assumes the parents are unrelated inbred lines, and a second version drops the inbred assumption.
- Recorded pedigree, which uses the full multi-generation ancestry. In half of the scenarios we removed 20% of the parent identities to mimic incomplete records.

The parent-name and pedigree methods start from the same balanced location profiles as random allocation and then swap whole profiles between lines. Copies per line, location totals and classical efficiency stay exactly the same, so whatever these two methods gain, they gain without a single extra plot.

To score an allocation we used three measures:

- G\* tells us how much less related the lines sharing a location are than they would be under a random assignment of the same profiles. Zero means no better than chance; 0.03 means the allocation put 3% less relatedness inside locations than chance would.
- U counts under-covered cells. These are entry–location cells where the line has no plot (sparse) or only one plot (p-rep), and where no relative at relationship 0.25 or higher is tested there (sparse) or has its second plot there (p-rep), and no related check covers the cell.
- PEV and design reliability come from a multi-environment mixed model with the true relationships, at heritabilities of 0.2 and 0.5 and between-location genetic correlations of 0.3 and 0.7.

The search methods optimize G\* and U directly, so of course they win on those. The real test is PEV, which no method optimizes. The [technical appendix](/blog/family-or-pedigree/appendix.html) has the exact definitions.

## The benchmark

We simulated 72 self-pollinated breeding programs. In each one, breeders cross inbred parents and every cross produces a family of inbred lines. The programs differ in five ways: mean family size (2, 5 or 20 lines), how many cycles of pedigree history are on record (1, 3 or 6), the size of the founder pool (40 or 150), the share of three-way crosses (0 or 30%) and the share of lost parent records (0 or 20%). We combined every program with 12 trial designs: 100 or 600 entries, 4 or 6 locations, and three copy numbers per line (two sparse, one p-rep), with 4 checks per location. We also ran 9 of these designs with one extra entry, so that location totals could not divide evenly. With 10 replicates and six methods, that adds up to 90,720 allocations.

Within each replicate, all six methods allocated the same lines with the same random seeds and the same number of plots, and we scored every allocation under the true relationships. That makes every comparison a paired one.

We pre-registered one comparison: full pedigree versus parent names. We fixed its decision rule and computed its threshold from a separate pilot before the main run. Every other comparison is descriptive. A caveat about the classical comparator: we ran the research build of FielDHub's block engine, and today's FielDHub 1.7.0 default differs from it. We did not test the 1.7.0 default, so we cannot say that it also spreads relatives like a random draw. [Appendix §4](/blog/family-or-pedigree/appendix.html#the-comparators) explains the difference.

What does an allocation actually look like? Figure 2 shows one sparse replicate from the typical scenario: 100 lines, 4 locations and 2 copies per line. The benchmark stored a hash of each allocation instead of the allocation itself, so we regenerated the ones we show (1,092 allocations in 182 replicates) from the stored seeds and checked that every one matched its hash.

![Five heatmaps of one sparse replicate, 100 lines grouped by full-sib family across four locations, one per allocation method](figures/fig-02.png)

**Figure 2.** One sparse replicate (100 lines in 15 full-sib families, 4 locations, 2 copies per line; dark rules separate families), allocated by five methods and scored under the true relationships. We picked this replicate with a rule fixed beforehand. It turned out to be the classical method's least favourable of its 10 (G\* from -0.010 to 0.013), so the family-versus-classical contrast shown (0.027) is larger than its 10-replicate average (0.020). The [appendix](/blog/family-or-pedigree/appendix.html) shows a p-rep example.

Look at the largest family, at the top (17 lines). Classical allocation spread its copies over the four locations as 8, 10, 3, 13, and random allocation as 8, 10, 9, 7. Round-robin gave 9, 8, 8, 9 and the parent-name search gave 8, 9, 8, 9, both close to even.

## What family information changes

![Paired differences from classical allocation in relationship score, under-covered cells, mean PEV and design reliability, for sparse and p-rep designs](figures/fig-03.png)

**Figure 3.** Paired differences from classical allocation, weighting the 72 scenarios × 12 designs equally (10 replicates each), with 95% cluster-robust intervals. PEV and reliability use h² = 0.2 and $r_g$ = 0.3; the appendix shows the other three settings, which point the same way. Each row shares one axis across design types, so the p-rep precision differences really are that close to zero. Here U is a share of all entry–location cells.

Four things stand out in Figure 3.

First, classical allocation behaved like random allocation as far as relatives are concerned. Its G\* difference from balanced random allocation was 0.0007 [-0.0003, 0.0016], and its intervals for coverage and PEV also included zero. That does not prove the two are equivalent, but in this benchmark classical allocation spread relatives no better and no worse than chance.

Second, family information clearly changed the spread. With parent names, G\* rose over classical allocation by 0.0190 in sparse designs and 0.0625 in p-rep designs. The share of under-covered cells, out of the cells the allocation controls and averaged over all allocations, fell from 0.69% to 0.26% in sparse designs and from 3.0% to 1.1% in p-rep designs. That is a drop of more than 60%, although from shares that were small to begin with. What does that mean for a breeder? Take families of about five lines in sparse designs. Under classical allocation, 21% of the families big enough to reach every location still missed at least one. Under the parent-name search, 2% did (an exploratory summary of regenerated replicates; appendix §11).

Third, precision improved consistently but by little, and almost all of the improvement came in sparse designs. Compared with classical allocation, the parent-name method lowered the mean PEV of untested cells by 0.38% to 1.03% across the four model settings. At a heritability of 0.2 and a genetic correlation of 0.3, design reliability went from 0.2304 to 0.2355. In p-rep designs, PEV fell by only 0.019% to 0.033%.

Fourth, most of the gain needed nothing more than a family label. Round-robin, with no search and no parent names, captured 70% of the parent-name method's G\* gain and about 74% of its sparse PEV gain.

## Does the full pedigree help?

This was the pre-registered question: does the full recorded pedigree beat parent names by enough to matter? The decision uses 60 of the 72 programs. In the other 12 (one cycle of history and no three-way crosses), the pedigree and the parent names carry identical information, so the two methods tie by construction. That leaves 60 programs × 12 designs = 720 cells. We defined "enough" before the main run. The lower 95% bound of the pedigree's G\* gain had to reach a threshold T, set at one tenth of what parent names gained over random allocation in the pilot. That gave T = 0.0030354597. Coverage and PEV also had to be no worse.

|                                                     |vs parent-name family (decision) |vs non-inbred variant (sensitivity) |
|:----------------------------------------------------|:--------------------------------|:-----------------------------------|
|Gain in G* (pedigree minus comparator)               |0.0006708 [0.0006433, 0.0006982] |0.0006814 [0.0006517, 0.0007110]    |
|Rule 1: lower 95% bound reaches T                    |Not met                          |Not met                             |
|Change in under-covered cells per cell (U, τ = 0.25) |-0.000229 [-0.000263, -0.000196] |-0.000226 [-0.000263, -0.000189]    |
|Rule 2: not worse (upper bound at most 0.001)        |Met                              |Met                                 |
|Relative PEV change, range over 4 settings           |+0.0015% to +0.0056%             |+0.0032% to +0.0103%                |
|Largest upper 95% bound of the PEV change            |0.0063%                          |0.0110%                             |
|Rule 3: not worse (each upper bound at most 0.5%)    |Met                              |Met                                 |
|PEV better at any setting (upper bound below 0)      |0 of 4                           |0 of 4                              |
|**Meets the pre-registered rule**                    |**No**                           |**No**                              |

The answer is no. The pedigree's average gain was 0.0006708 [0.0006433, 0.0006982], about 22% of the threshold. Put another way, the full pedigree added 2.2% on top of what parent names had already gained over random allocation. The non-inbred version of the parent-name method gave the same answer. The pedigree did not improve PEV at any of the four settings either; its PEV was in fact a hair higher than with parent names (by 0.0015% to 0.0056%), far inside the margin we had set.

You might notice that the interval for the gain excludes zero, so in a narrow statistical sense the pedigree does better. With 720 cells and at least 10 replicates each, almost any non-zero difference becomes statistically detectable. That was never our question. We asked whether the gain is large enough to matter, we wrote down what "large enough" means before seeing the results, and the pedigree did not get there. Changing the rule now would undo the point of fixing it first.

![Distribution of the pedigree gain over parent names across 720 decision cells, and stratum averages, both against the pre-registered threshold](figures/fig-04.png)

**Figure 4.** The value of the full pedigree over parent names, against the frozen threshold T (dashed red). (a) Distribution of the 720 per-cell mean gains; cells beyond 0.01 sit at the edge (the largest is 0.0186). (b) Averages within each level of the scenario factors and by design type. With one cycle of history the pedigree and the labels carry the same information, so the gain there is exactly zero.

The gain was uneven. In 41 of the 720 cells the average gain exceeded T (35 of them p-rep, 32 with families of two), but no group came close on average. The strongest scenario group, mean family size 2, reached 47% of T, and p-rep designs as a whole reached 50%. The full pedigree helps most when families are small, so programs like that may find pockets where it pays off. The pre-registered answer, though, is the grid average.

## Why better spread bought so little precision

![Bar chart comparing the percentage drop in under-covered cells with the much smaller percentage change in mean PEV](figures/fig-05.png)

**Figure 5.** Two outcomes for the same allocations, on one percentage scale. Under-covered cells: change in the share of controlled cells with no relative present, starting from the classical level of 0.69% (sparse) or 3.02% (p-rep). PEV: mean paired relative change in the mean PEV of target cells.

Figure 5 puts both outcomes on one scale. With the two search methods, under-covered cells fell by about 63% to 65% (round-robin: about 38 to 40%), while PEV changed by about 1% or less. Why such a gap? There are three reasons.

The information budget does not change. Every method tests every line the same number of times, so allocation can move observations around but cannot add any.

The line's own data dominate. The model predicts an untested cell mainly from the same line at its other locations. That is also why the PEV gain was largest when the genetic correlation between locations was low (a line's other locations say less) and heritability was high (relatives' plots say more).

Coverage is an on/off count. A cell counts as covered as soon as one relative is there, while PEV changes gradually and levels off.

We had also pre-registered a check on how the two scales connect, outside the decision rule. Within a design cell, replicates where the pedigree gained 0.01 more G\* over parent names had 0.07% to 0.20% lower PEV in sparse designs. In p-rep designs the slope was roughly 40 to 110 times smaller. This is a within-cell association for that one comparison, so we would not use it to convert other G\* gains into precision.

## Why sparse and p-rep trials behave differently

![Median relationship-score gain and PEV change against the number of entries, for sparse and p-rep designs](figures/fig-06.png)

**Figure 6.** Pedigree-aware minus classical allocation across a descriptive sweep of trial sizes (typical scenario; 3 to 6 replicates per design; 3 to 6 locations and every copy number; medians at each number of entries). PEV at h² = 0.2 and $r_g$ = 0.3. The [appendix](/blog/family-or-pedigree/appendix.html) has an interactive view of every design.

Here is a puzzle. In p-rep designs the relationship scores moved more than in sparse designs, yet precision barely changed. The two designs use their plots differently. In a p-rep trial every line already has a plot at every location, and the allocation only decides where the extra copy goes, so every cell the model has to predict already has its own observation. In a sparse trial the allocation decides which cells have no observation of the line at all, and that is where relatives tested at the same location add information.

Even in sparse trials the effect fades as the trial grows. In the sweep, the median PEV reduction peaked at 0.84% with 50 entries and then shrank to 0.22% with 2,000 (it was 0.51% with 20). A likely reason: with that many lines from the same 40 founders, every location already holds plenty of relatives of every line, whatever the allocation does.

## Conclusions

Classical allocation across locations is blind to family structure, and the classical engine we benchmarked spread relatives no better than a balanced random draw. Giving the allocation family information changes that. Families end up at more locations, and fewer untested or single-copy cells lack a tested or duplicated relative at the same location. Most of this comes from simply knowing the full-sib families. Parent names improve it a little further, and the recorded multi-generation pedigree adds an amount that our pre-registered rule judged negligible.

The precision payoff is modest: about 1% or less off the mean PEV of untested cells in sparse trials (0.4% to 1.0% across our four settings), and practically nothing in p-rep trials. This is a model-based number from simulated inbred-line programs, not a measured gain in accuracy, selection or yield.

So is it worth doing? Spreading families costs nothing in plots, and it may help in ways a PEV number misses, such as keeping every family in the data when drought or disease wipes out a site (we did not measure that). What the evidence does say is that a plain family label gets you most of the way. Whether that justifies a simple family option in FielDHub is a software decision, and we will make it separately from this article.

## What we did not test

Our programs are simulated and self-pollinated, and the 72 scenarios form a factorial grid that does not stand for any particular real program. We did not include hybrid or clonal programs, real pedigrees or real entry lists. Our precision measure comes from one model family with known variances: compound symmetry across locations, the true relationship matrix, and no within-location blocking or spatial terms. Heterogeneous variances, factor-analytic G×E or genomic relationships could change the magnitudes.

We also do not claim a new method. Rio et al. (2022) optimized multi-environment designs for reliability using genomic relationships. Montesinos-López et al. (2022) showed that incomplete-block allocation of lines to environments beats random allocation for sparse genomic prediction. Atanda, Raymon and Worral (2026) ranked sparse and p-rep layouts with marker-based relationships. Our relationship score is a pedigree version of Laloë's (1993) connectedness ideas. What we add is two things. We pre-registered how much a full pedigree must gain over parent names, with the same plots, and measured it. And we looked at how relationship scores carry over into precision in sparse and p-rep trials.

## Reproducibility

Every number and figure here is computed directly from the benchmark results. The full code behind this article is available on GitHub: [DidierMurilloF/METFamilyAllocationBlog](https://github.com/DidierMurilloF/METFamilyAllocationBlog). The [technical appendix](/blog/family-or-pedigree/appendix.html) has the full definitions and tables.

## References

Atanda, S. A., Raymon, G., and Worral, H. (2026). Genomic relationship-aware sparse multi-environment trial design for optimizing breeding plot allocation. *Research Square* preprint, version 1 (not peer reviewed at the time of writing). https://doi.org/10.21203/rs.3.rs-9636159/v1

Bueno Filho, J. S. de S., and Gilmour, S. G. (2003). Planning incomplete block experiments when treatments are genetically related. *Biometrics*, 59(2), 375–381. https://doi.org/10.1111/1541-0420.00044

Edmondson, R. N. (2020). Multi-level block designs for comparative experiments. *Journal of Agricultural, Biological and Environmental Statistics*, 25(4), 500–522. https://doi.org/10.1007/s13253-020-00416-0

Laloë, D. (1993). Precision and information in linear models of genetic evaluation. *Genetics Selection Evolution*, 25(6), 557–576. https://doi.org/10.1186/1297-9686-25-6-557

Montesinos-López, O. A., Montesinos-López, A., Acosta, R., Varshney, R. K., Bentley, A., and Crossa, J. (2022). Using an incomplete block design to allocate lines to environments improves sparse genome-based prediction in plant breeding. *The Plant Genome*, 15(1), e20194. https://doi.org/10.1002/tpg2.20194

Murillo, D. A., Gezan, S. A., Heilman, A. M., Walk, T. C., Aparicio, J. S., and Horsley, R. D. (2021). FielDHub: a Shiny app for design of experiments in life sciences. *Journal of Open Source Software*, 6(61), 3122. https://doi.org/10.21105/joss.03122

Rio, S., Akdemir, D., Carvalho, T., and Isidro y Sánchez, J. (2022). Assessment of genomic prediction reliability and optimization of experimental designs in multi-environment trials. *Theoretical and Applied Genetics*, 135(2), 405–419. https://doi.org/10.1007/s00122-021-03972-2

