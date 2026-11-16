

> Compare your minimap2 mapping stats from the lab (chromosome 9 only) against the whole-genome run. Which stats are red flags now that you have something to compare them to? Cite the actual numbers.

* Reads Mapped
     * Chromosome 9: 1,947,086
     * Whole Genome: 2,170,659
* Reads Unmapped
     * Chromosome 9: 225,603
     * Whole Genome: 2030
* Reads Mapped but MQ=0
     * Chromosome 9: 10,973
     * Whole Genome: 2,101
* Non-primary Alignments
     * Chromosome 9: 6,204,293
     * Whole Genome: 1,255,712
* Supplementary Alignments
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

| Analysis | Total | DEL | DUP | INS | INV | TRA |
|---|---|---|---|---|---|---|
| Chromosome 9 Only | 30,095 | 15,608 | 529 | 13,754 | 204 | 0 |
| Full Genome | 77,886 | 41,156 | 174 | 33,394 | 334 | 2,828 |


> This result is surprising. We normally map long reads to a complete reference, but can you think of a situation where you would only have a partial reference? Would this level of mismapping lead you to an incorrect conclusion in that situation? There is no single right answer — give a well-reasoned perspective.


<img width="329" height="196" alt="image" src="https://github.com/user-attachments/assets/e1a15010-3f93-4eac-982b-84329bae6205" width="400" align="left" />

When I first read this question, I immediately thought of *Dryopteris "semicristata"*. In North America, the fern genus *Dryopteris* forms a hybrid complex (often dubbed "Dryopteris Hell"). The image on the left shows some of the complex with a focus on *Dryopteris "semicristata"*. This is a presumed extinct diploid parental lineage for the tetraploids *D. carthusiana* and *D. cristata* (fun fact, all *Dryopteris* species in North America with a `C*` specific epithet  are polyploids, with *clintoniana* being a hexaploid and the rest being tetraploid). I could imagine a scenario where someone wants to study either *D. carthusiana* and *D. cristata* and using a genome from the surviving diploid parental linage to map against (since big, tetraploid genomes are an issue to work with). The formation of hybrid complexes is relatively common in ferns of temperate regions (although more people are now looking at hybrid complexes in the tropics), with at least 13 other complexes across fern and lycophyte lineages. 

I could also imagine a similar, but more generalized, scenario if you have the reference genome for one species but from one biological sex of the species (e.g. you have long reads from a black bear male but your reference genome was made on a female black bear genome). 

<br clear="all">




