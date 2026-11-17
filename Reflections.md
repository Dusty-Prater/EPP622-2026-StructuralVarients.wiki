

> Compare your minimap2 mapping stats from the lab (chromosome 9 only) against the whole-genome run. Which stats are red flags now that you have something to compare them to? Cite the actual numbers.

For this question, I opened up the two stats files `CherBrave3.fq.gz.stats.txt` (for the Whole Genome Mapping) and `CherBrave3.stats.txt` (for the Chromosome 9 Mapping) and noted down anytime I saw a difference in numbers. I recorded them below for convenience. 

I think the biggest red flag was one of the first things I noticed. We mapped almost the same amount of structural variants (SV) from Chromosome 9 as we did in the Whole Genome (1,947,086 vs 2,170,659). My thought process is that the "criteria" or "cutoff" for what a SV is probably very low, so our Chromosome 9 mapping probably has a bunch of False Positives (i.e. the software is saying there is a SV here, when in truth it could be somewhere else in the genome and potentially a different type of SV). This is supported by the data from `Reads Mapped but MQ=0`, `Non-primary Alignments`, and `Supplementary Alignments` we see much higher values for our Chromosome 9 Mapping than the Whole Genome Mapping. This suggests that our read mapper had more instances of mapping reads that are anything but primary. 

* Reads Mapped
     * Chromosome 9: 1,947,086
     * Whole Genome: 2,170,659
* Reads Unmapped
     * Chromosome 9: 225,603
     * Whole Genome: 2030
* Reads Mapped but MQ=0 (Low confidence that the read actually belongs here)
     * Chromosome 9: 10,973
     * Whole Genome: 2,101
* Non-primary Alignments (Reads that map equally well in different locations)
     * Chromosome 9: 6,204,293
     * Whole Genome: 1,255,712
* Supplementary Alignments (Reads that map but are "split" up)
     * Chromosome 9: 4,331,364
     * Whole Genome: 1,255,712
* Bases Mapped (cigar)
     * Chromosome 9: 17,978,443,922
     * Whole Genome: 32,050,847,037
* Mismatches
     * Chromosome 9: 2,221,073,767
     * Whole Genome: 1,577,390,090
* Error Rate = (Mismatches/Bases Mapped (cigar))
     * Chromosome 9: 1.235409e-01
     * Whole Genome: 4.921524e-02





> How many SV calls on chromosome 9 did we get in lab, and how many do you get on chromosome 9 when you map to the whole genome? Break the comparison down by SV type. How do you interpret the change?

We found a total of 30,095 SVs on Chromosome 9 in the lab, but when I mapped to the whole genome, we only found 6,038 SVs. Overall we found fewer SVs on Chromosome 9 when we mapped to the full genome. This makes sense as we gave the mapper more places to align reads to (so we should expect fewer reads overall), and since some of the reads mapped elsewhere, that likely changed what type of SV they were interpreted as.



**SV type** | **Chromosome-9-only mapping** | **Whole-genome mapping, Chr9 calls only** | **Change**
-- | -- | -- | --
Deletions | 15,608 | 3,349 | −12,259
Duplications | 529 | 13 | −516
Insertions | 13,754 | 2,573 | −11,181
Inversions | 204 | 19 | −185
Translocations | 0 | 84 | +84
**Total** | 30,095 | 6,038 | −24,057



> This result is surprising. We normally map long reads to a complete reference, but can you think of a situation where you would only have a partial reference? Would this level of mismapping lead you to an incorrect conclusion in that situation? There is no single right answer — give a well-reasoned perspective.


<img width="329" height="196" alt="image" src="https://github.com/user-attachments/assets/e1a15010-3f93-4eac-982b-84329bae6205" width="400" align="left" />

When I first read this question, I immediately thought of *Dryopteris "semicristata"*. In North America, the fern genus *Dryopteris* forms a hybrid complex (often dubbed "Dryopteris Hell"). The image on the left shows some of the complex with a focus on *Dryopteris "semicristata"*. This is a presumed extinct diploid parental lineage for the tetraploids *D. carthusiana* and *D. cristata* (fun fact, all *Dryopteris* species in North America with a `C*` specific epithet  are polyploids, with *clintoniana* being a hexaploid and the rest being tetraploid). I could imagine a scenario where someone wants to study either *D. carthusiana* and *D. cristata* and using a genome from the surviving diploid parental linage to map against (since big, tetraploid genomes are an issue to work with). The formation of hybrid complexes is relatively common in ferns of temperate regions (although more people are now looking at hybrid complexes in the tropics), with at least 13 other complexes across fern and lycophyte lineages. 

I could also imagine a similar, but more generalized, scenario if you have the reference genome for one species but from one biological sex of the species (e.g. you have long reads from a black bear male but your reference genome was made on a female black bear genome). 

<br clear="all">




