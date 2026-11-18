

> Compare your minimap2 mapping stats from the lab (chromosome 9 only) against the whole-genome run. Which stats are red flags now that you have something to compare them to? Cite the actual numbers.

For this question, I opened up the two stats files `CherBrave3.fq.gz.stats.txt` (for the Whole Genome Mapping) and `CherBrave3.stats.txt` (for the Chromosome 9 Mapping) and noted down anytime I saw a difference in numbers. I recorded them below for convenience. 

I think the biggest red flag was one of the first difference I noticed. We mapped almost the same amount of structural variants (SV) from Chromosome 9 as we did in the Whole Genome (1,947,086 vs 2,170,659). My thought process is that the "criteria" or "cutoff" for what a SV is probably very low, so our Chromosome 9 mapping probably has a bunch of **false positives** (i.e. the software is saying there is a SV here, when in truth it could be somewhere else in the genome and potentially a different type of SV). This is supported by the data from `Reads Mapped but MQ=0`, `Non-primary Alignments`, and `Supplementary Alignments` we see much higher values for our Chromosome 9 Mapping than the Whole Genome Mapping. Specifically, we had 8,872 more reads mapped with very low confidence in our Chromosome 9 Mapping; 4,948,581 more non-primary alignments in our Chromosome 9 Mapping; and 3,105,652 more supplementary alignments in our Chromosome 9 Mapping. This suggests that our read mapper had more instances of mapping reads that are anything but primary, making me think that it did its best to map all our reads even though they may not be from that locus. 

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

We found a total of 30,095 SVs on Chromosome 9 in the lab, but when I mapped to the whole genome, we only found 6,038 SVs. Overall we found fewer SVs on Chromosome 9 when we mapped to the full genome. Some reads previously placed on chromosome 9 may instead map elsewhere and that likely changed what type of SV they were interpreted as. In addition to comparing the amount of SVs between the mappings, I tried making a little visual of what I think is happening below, as I am still wrapping my mind around it.  

**Translocations** are the easiest to explain, and they also buck the trend, as we found 84 more translocations when mapping to the whole genome. By definition, translocations involve moving pieces of DNA between chromosomes. Since our whole genome mapping has more than just chromosome 9, we were able to find more instances of translocations. 

**Duplications** decreased from 529 to 13. Some of these reads map have mapped to a locus on Chromosome 9 but had an extra bit of DNA included relative to the reference, which gave the illusion of their being many copies of a segment of DNA in this region relative to the reference. But there was actually a better fitting locus position elsewhere in the genome, so those duplications on chromosome 9 decreased. 

<img width="358" height="143" alt="image" src="https://github.com/user-attachments/assets/e6d56169-bde0-41cf-865d-734b19e610da" />


**Inversions** decreased the least out of all SV types with a decrease of 185 between the two mappings, but got rid of ~90% of reported inversions. I think the mapper may have incorrectly mapped reads that had segments of DNA in opposing orientations relative to chromosome 9's reference, which then made it appear like there were more inversions than there actual were. 

<img width="322" height="120" alt="image" src="https://github.com/user-attachments/assets/9a140c6f-c236-4e13-ab8d-8dd2cbbee92e" />


**Insertions** and **Deletions** describe presence and absence of DNA segments within a chromosome relative to a reference sequence. We see a decrease of 12,259 Deletions and 11,181 Insertions. What I think happened here is that reads that had some reads were mapped to specific loci on Chromosome 9, based off of rough similarity at certain points along the read, and then cuteSV recorded instances of presence and absence within those reads. However, whenever the read was mapped to its right location, that caused the number of InDels on Chromosome 9 to decrease.

<img width="324" height="276" alt="image" src="https://github.com/user-attachments/assets/02668ffa-6b7d-4afe-8d18-d145dec73de3" />




**SV type** | **Chromosome-9-only mapping** | **Whole-genome mapping, Chr9 calls only** | **Change**
-- | -- | -- | --
Deletions | 15,608 | 3,349 | −12,259
Duplications | 529 | 13 | −516
Insertions | 13,754 | 2,573 | −11,181
Inversions | 204 | 19 | −185
Translocations | 0 | 84 | +84
**Total** | 30,095 | 6,038 | −24,057



> This result is surprising. We normally map long reads to a complete reference, but can you think of a situation where you would only have a partial reference? Would this level of mismapping lead you to an incorrect conclusion in that situation? There is no single right answer — give a well-reasoned perspective.


I was pretty surprised that the mapper and cuteSV made so many "false positives" when working on Chromosome 9. I bet there is some type of flag or additional stats you could get that to filter out reads that were mapped with low confidence to help minimize it, but it isn't turned on by default.  

<img width="329" height="196" alt="image" src="https://github.com/user-attachments/assets/e1a15010-3f93-4eac-982b-84329bae6205" width="400" align="left" />

When I first read this question, I immediately thought of *Dryopteris "semicristata"* and how one could get in trouble by using a parital reference. In North America, the fern genus *Dryopteris* forms a hybrid complex with many of the byrids growing right next to their parents (localities like this are often dubbed "Dryopteris Hell"). The image on the left shows some of the complex with a focus on *Dryopteris "semicristata"*. This is a presumed extinct diploid parental lineage for the tetraploids *D. carthusiana* and *D. cristata* (fun fact, all *Dryopteris* species in North America with a `C*` specific epithet  are polyploids, with *clintoniana* being a hexaploid and the rest being tetraploid). I could imagine a scenario where someone wants to study either *D. carthusiana* or *D. cristata* and gets a reference genome from one of the surviving diploid parental linage to map against, but they don't consider the fact that 50% of the tetraploids genome would be missing. 

The formation of hybrid complexes is relatively common in ferns of temperate regions (although more people are now looking at hybrid complexes in the tropics), with at least 14 other complexes across fern and lycophyte lineages, so this could happen in other families too. I could also imagine a similar, but more generalized, scenario if you have the reference genome for one species but from one biological sex of the species (e.g. you have long reads from a black bear male but your reference genome was made on a female black bear genome). 

In either case, you would be more prone to making discoveries of SVs that aren't really there (False Positives). I would imagine that the impact of False Positives may be bigger in a *Dryopteris*-like scenario, where you are missing large portions of the genome relative to missing a single chromosome in the bear example. I think you could end up with the wrong conclusions if you were unaware of the true genomic makeup of the organism. Like if you thought your tetraploid *Dryopteris* was the result of autopolyploidy instead of allopolyploidy followed by whole genome duplication, you could say there were a lot more differences accumulated in the tetraploid lineage, when in truth it could be that the differences you see are actually because of its other parents genome, while the other parent genome is relatively unchanged. However, if you did know the broad scale genomics of your organism, you may implement more filtering and quality control steps to minimize false positives. 

<br clear="all">




