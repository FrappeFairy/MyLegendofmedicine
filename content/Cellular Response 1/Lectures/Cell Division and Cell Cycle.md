---
tags: [Cell_Cycle, Cell_Division, CR1, IMU, med]
type: lecture
category: Genetics and Molecular Biology
kcp: kcp1
lecture: 9
aliases: [Cell Cycle]
Created: 2026-10-22 17:39
Modified: 2026-12-15 18:05
---

## Learning outcomes
1. [[#Describe the structure and composition of chromosome]]
2. [[#Outline the function and types of cell division]]
3. [[#Describe the stages of the cell cycle]]
4. [[#Define the phases of mitosis and cytokinesis]]
5. [[#Outline the regulation of cell cycle progression by cyclins and cyclin-dependent protein kinases]]
6. [[#Distinguish between mitosis and meiosis, understanding their significance and list the various errors that occur during meiosis]]

## Describe the structure and composition of chromosome
DNA can be found in 2 forms:
1. **[[Chromatin]]:** the loose, uncoiled form of DNA and proteins in the nucleus. DNA is wound around histone proteins like "beads on a string" (nucleosomes), forming chromatin fibres. It condenses to form chromosomes during mitosis
2. **[[Chromosome]]:** the tightly wound, condensed form of chromatin, with either 2 sister chromatids or 1 chromatid
	- The 2 sister chromatids are joined at the **centromere**
	- The ends are **telomeres**

## Outline the function and types of cell division
- Cell division starts with zygote formation
- An adult human has about 100,000 billion cells
- It replaces cells that have been damaged, aged or died
- Tens of millions of cells are dividing at any moment in an adult

### Types
1. **[[Mitosis]]:** a eukaryotic cell duplicates its DNA, then divides into 2 daughter cells
	- Each daughter cell has exactly the same genetic material as the mother cell
	- Each gets roughly an equal share of the other cell components
2. **[[Meiosis]]:** happens in organisms that reproduce sexually
	- Nuclear division where the chromosome number is halved ($2n \rightarrow n$)
	- Two rounds of nuclear and cell division: meiosis I and meiosis II

## Describe the stages of the cell cycle
Two major phases, visible under the light microscope:
1. **Interphase:** the bulk of the cycle
	- **G1 (1st gap):** the cell grows and does its normal metabolism, organelles (not chromosomes) are duplicated. It doubles its mass and monitors its environment and size. It can pause here in a resting state, **G0** (cell cycle arrest)
	- **S (synthesis):** DNA replication, so each of the 46 chromosomes is duplicated
	- **G2 (2nd gap):** further growth, preparing for mitosis
2. **M phase (mitotic):** short
	- **Mitosis:** duplicated chromosomes are separated into 2 nuclei
	- **Cytokinesis:** the whole cell and cytoplasm divide into 2 daughter cells

> [!question]- Formative: What is G0 (quiescent phase) of the cell cycle?
> A resting state that a cell can exit into from G1, where it stops dividing (cell cycle arrest). Stable cells like hepatocytes sit in G0 and can be pushed back into G1 after injury.

## Define the phases of mitosis and cytokinesis
Mitosis was discovered in 1882. It's a highly ordered, tightly regulated series of events where the cell duplicates its contents and divides into 2 identical cells.

| Phase | Key events |
| --- | --- |
| **Prophase** | Chromatin coils and condenses into chromosomes, each made of 2 sister chromatids joined at the centromere. Cytoskeleton disassembles and the mitotic spindle forms. Golgi and ER fragment |
| **Prometaphase** | Nuclear envelope breaks up. Microtubules extend to the equator and attach to kinetochores. Asters radiate from centrioles and anchor to the plasma membrane |
| **Metaphase** | Centrioles at opposite poles. Chromosomes line up at the metaphase plate, attached to both poles |
| **Anaphase** | Centromeres split and the sister chromatids separate, moving along microtubules to opposite poles. Both poles end up with equal chromosomes |
| **Telophase** | Chromosomes cluster at the poles and uncoil. Nuclear envelope and nucleolus reform. Golgi and ER reform |
| **Cytokinesis** | Cleavage furrow forms near the metaphase plate. Actin microfilaments contract, the furrow deepens and the cell is pinched into 2. Spindle breaks down |

**Outcome of mitosis:** 2 identical daughter cells each time (1, 2, 4, 8…).

> [!question]- Formative: Why is mitosis called equational division?
> Because the daughter cells get exactly the same number (and set) of chromosomes as the parent cell: 2n stays 2n.

## Outline the regulation of cell cycle progression by cyclins and cyclin-dependent protein kinases
The phases must be precisely coordinated, follow the correct order, and each must be finished before the next begins. Otherwise you get **errors: chromosomal alterations** (chromosomes or parts of them lost, rearranged, or distributed unequally between the 2 daughter cells).

**Why regulate it?** So the daughter cells are viable and each has the same DNA as the parent cell.

Cell division is controlled by: cell size, cell-to-cell contact, growth factors, nutrients, and regulatory proteins and protein kinases.

### Checkpoints
1. **End of G1, before S (G1 checkpoint):** is the cell big enough? Is the environment favourable? If not, it can exit to G0
2. **End of G2, before mitosis (G2 checkpoint):** is the cell big enough? Is the environment favourable? Is all the DNA replicated?
3. **At metaphase:** are all the chromosomes aligned on the spindle?

### Growth factors
- Specific positive signals to grow and divide: polypeptide hormones, growth factors and cytokines
- Growth factors bind **specific receptors** and start **intracellular signals** that counter the negative controls in resting cells
- Proliferation needs a combination of growth factors

| Factor | Specificity | Representative action |
| --- | --- | --- |
| Platelet-derived growth factor (PDGF) | Broad | Connective tissue cells and neuroglial cells |
| Interleukin-2 (IL-2) | Narrow | Activated T lymphocytes |
| Insulin-like growth factor (IGF) | Broad | Collaborates with other growth factors |

### Cyclins and cyclin-dependent kinases
The cell cycle is driven by CDK + cyclin (2001 Nobel Prize: Hartwell, Hunt and Nurse, "key regulators of the cell cycle").
1. **[[Cyclin-Dependent Kinase|Cyclin-dependent kinases]] (Cdk):** enzymes that are inactive until they bind a specific cyclin. Cdk1 for M phase, Cdk2 for S phase
2. **[[Cyclin|Cyclins]]:** proteins made and destroyed in a cycle every cell cycle (mitotic cyclins, G1 cyclins)

- M-cyclin + Cdk = M-Cdk, aka **MPF (M-phase promoting factor)**, which triggers mitosis. Cyclin builds up through interphase and drops sharply at each mitosis, and MPF activity peaks only at mitosis
- S-cyclin + Cdk = S-Cdk (SPF), which triggers DNA replication
- Cyclins are destroyed after each phase

| Cyclin + CDK | Drives |
| --- | --- |
| **Cyclin D + CDK4/CDK6** | Past the restriction point at the G1/S boundary |
| **Cyclin E and A + CDK2** | Start of DNA synthesis (early S phase) |
| **Cyclin B + CDK1** | G2 to M transition |

(There's no cyclin C in the lecture's scheme.)

### Disease arising from mitosis: cancer
- Cancer cells don't respond to the body's normal controls: they ignore density-dependent inhibition, keep multiplying until nutrients run out, have random restriction points, divide excessively and invade other tissues
- Caused by loss of normal **tumour suppressor** function: pRb, p53, PTEN etc.
- **p53 pathway:** DNA damage (e.g. X-rays) activates a kinase that phosphorylates p53. Normally Mdm2 binds p53 and sends it to be destroyed, but phosphorylated p53 is stable and active. It switches on the p21 gene, and p21 inhibits the cyclin-CDKs, so the cycle stops (arrest) to allow repair

## Distinguish between mitosis and meiosis, understanding their significance and list the various errors that occur during meiosis

### Meiosis I
- DNA recombination by complementary base pairing drives pairing of homologous chromosomes and their segregation
- **Prophase I** is extended, with 5 stages:
	1. **Leptotene:** replicated chromosomes condense
	2. **Zygotene:** synapsis begins (homologues pair, synaptonemal complex forms)
	3. **Pachytene:** bivalent (tetrad) formed, crossing over happens
	4. **Diplotene:** synaptonemal complex dissolves, homologues held together at chiasmata
	5. **Diakinesis:** chromosomes fully condensed, ready for metaphase I
- Crossing over follows the Holliday model of recombination
- **Metaphase I:** bivalents line up on the metaphase plate. Sister chromatid kinetochores face the same pole, homologous chromosomes face opposite poles
- **Anaphase I:** the chiasmata break and the **homologous chromosomes separate**. Sister chromatids stay attached at the centromere
- End of meiosis I: each daughter cell has one member of each homologous pair (still 2 sister chromatids)

### Meiosis II
Resembles mitosis: chromosomes line up at the metaphase plate, and at anaphase II the centromeres break and the **sister chromatids separate**. Result: 4 haploid daughter cells, each with single chromosomes.

### Mitosis vs meiosis

| | Mitosis | Meiosis |
| --- | --- | --- |
| **Divisions** | 1 | 2 (meiosis I and II) |
| **Daughter cells** | 2, identical | 4, genetically different |
| **Chromosome number** | Stays the same (2n $\rightarrow$ 2n) | Halved (2n $\rightarrow$ n) |
| **Homologues pair up (synapsis)** | No | Yes, in prophase I (tetrads) |
| **Crossing over** | No | Yes, in prophase I |
| **What separates at anaphase** | Sister chromatids | Anaphase I: homologous chromosomes. Anaphase II: sister chromatids |
| **Where** | Body (somatic) cells | Reproductive organs (gametogenesis) |

> [!question]- Formative: Distinguish anaphase of mitosis from anaphase I of meiosis
> Mitosis: centromeres split and **sister chromatids** go to opposite poles. Anaphase I of meiosis: centromeres don't split, the **homologous chromosomes** separate, each still made of 2 sister chromatids.

### Where meiosis happens
In the reproductive organs (gametogenesis):
- **Males:** spermatogenesis in the testes, about 200 million sperm a day throughout life
- **Females:** oogenesis in the ovaries, usually one egg each menstrual cycle, stops after menopause

### Significance of meiosis
1. **Sexual reproduction:** without meiosis, gamete fusion would double the chromosome number every generation
2. **Genetic variation:** new combinations of genes in gametes, from **independent assortment** of chromosomes (metaphase) and **crossing over** (prophase I)

### Errors in meiosis
**[[Non-Disjunction|Meiotic non-disjunction]]:** failure of chromosome pairs to separate normally during cell division.
- In **meiosis I:** all 4 gametes are abnormal (2 with an extra chromosome, 2 missing one)
- In **meiosis II:** 2 normal gametes, 1 with an extra chromosome and 1 missing one
- Example: **Down syndrome (trisomy 21)**, 3 copies of chromosome 21. Features: flattened nose and face, upward-slanting eyes, single palmar crease, short curved fifth finger, wide gap between the first and second toes
