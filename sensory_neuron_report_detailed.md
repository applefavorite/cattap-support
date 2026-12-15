# Sensory neurons across organs — DETAILED report, review, and methods

**This is the long version.** The short version (`sensory_neuron_report.md`) stays as the quick reference. This file expands every question, adds background, and adds a full **Methods** section — including compartmented microfluidic culture, your proposed 3-chamber design, and the in vivo/ex vivo equivalents.

**Method.** All primary claims come from PubMed; each source is cited with a DOI link. I read the full text of Zhao 2022, the Segal-lab translatome preprint, and the Prescott & Liberles review; other claims rest on abstracts and are flagged where that matters.

**Honesty notes.** Almost all of this is **mouse**. Preprints are flagged. The headline gap — different proteins in the two organ branches of one neuron (Q2) — is still unproven; the methods section is built around how you would actually test it.

---

## Executive summary: in vitro vs in vivo tools (and what they've shown)

**For Q2 (branch-specific transcription/protein): the chip tests the *mechanism* (can different local conditions drive different local molecules); in vivo tests the *reality* (do the true peripheral and central branches differ). Use both — neither alone suffices.**

### In vitro vs in vivo, side by side

| Axis | In vitro (compartmented chip) | In vivo (targeted + dissected terminals) |
|---|---|---|
| Impose a different condition on each branch | **Yes, directly** (left vs right chamber) | Only indirectly (manipulate one organ) |
| Single-neuron resolution | Yes (sparse plating) | No — population-level; add sparse labeling |
| Real peripheral/central branch identity | **Lost** (dissociation) | **Preserved** |
| Compare two distant organs | Hard (no organ identity in culture) | Possible but low yield (sparse terminals) |
| Transcription readout | axonal RNA-seq / ribosome profiling | axon-TRAP-RiboTag; Projection-seq; spatial omics |
| Protein readout | axonal-fraction MS / dynamic SILAC | surface / Split-TurboID → MS |
| Main artifact | chamber cross-contamination | contamination from surrounding cells |
| Two-branch comparison done? | **No** (only soma-vs-axon) | **No** (only peripheral-vs-central) |

### What these tools have actually been used to study, and the conclusions

| Tool | Study | Topic | Main conclusion |
|---|---|---|---|
| Microfluidic chip | Taylor 2005 [DOI](https://doi.org/10.1038/nmeth777) | axon injury/regeneration/transport; axon isolation | *Syp* mRNA localizes to axons, not *Camk2a*; enables pure axonal biochemistry |
| Chip + microarray | Taylor 2009 [DOI](https://doi.org/10.1523/JNEUROSCI.6130-08.2009) | CNS axonal mRNA, uninjured vs regenerating | CNS axons hold >300 mRNAs and translate locally; injury reshapes the axonal pool |
| Chip + RNA-seq (Axon-seq) | Nijssen 2018 [DOI](https://doi.org/10.1016/j.stemcr.2018.11.005) | motor-axon transcriptome in ALS | axon transcriptome distinct/smaller; energy + ribogenesis + TF mRNAs; 121 ALS-dysregulated transcripts |
| Chip co-culture (NMJ) | Zahavi 2015 [DOI](https://doi.org/10.1242/jcs.167544) | GDNF spatial action; degeneration | GDNF grows axons locally, aids soma survival; dying-back degeneration |
| Compartment TRAP | Segal lab 2025 (preprint) [DOI](https://doi.org/10.1101/2025.02.28.640799) | peripheral vs central branch identity | the two branches translate different mRNAs; RBPs SFPQ/SRSF10 sort them |
| axon-TRAP-RiboTag (in vivo) | Shigeoka 2016 [DOI](https://doi.org/10.1016/j.cell.2016.05.029) | visual-circuit wiring | axonal translatome is dynamic across development; adult axons tied to survival/neurodegeneration |
| RiboTag (in vivo) | Sanz 2009 [DOI](https://doi.org/10.1073/pnas.0907143106) | method: cell-type translatome | HA-ribosome pulldown isolates cell-type mRNA in vivo |
| in vivo iBioID | Spence/Uezu 2019 [DOI](https://doi.org/10.1038/s41467-019-08288-w) | nascent synapse proteome | found 60 synaptic proteins incl. CARMIL3 (spine maturation/AMPAR) |
| in vivo surface/Split-TurboID | Takano & Soderling 2021 [DOI](https://doi.org/10.1016/j.neures.2021.05.002) | tripartite synapse proteome | resolves synaptic-cleft/surface proteome in vivo |
| Projection-seq (in vivo) | Zhao 2022 [DOI](https://doi.org/10.1038/s41586-022-04515-5) | vagal interoceptive coding | organ/layer/modality 3D code; dual-organ neurons at borders; NTS convergence |
| in vivo NTS imaging | Ran 2022 [DOI](https://doi.org/10.1038/s41586-022-05139-5) | brainstem map of visceral sensation | NTS neurons organ-tuned, topographic by body position; inhibition sharpens |
| genetically-guided afferents | Williams 2016 [DOI](https://doi.org/10.1016/j.cell.2016.05.011) | gut stretch vs nutrient sensing | distinct GPR65/GLP1R subtypes; intestinal mechanoreceptors drive feeding |

**Pattern:** chips were used mostly for **axon injury/regeneration, ALS, and local-translation biology** (soma-vs-axon); the in vivo translatome/proteome tools were built for **circuit wiring and synapse composition**, then extended to **visceral/vagal organ coding**. None has done the two-organ-branch comparison — that is your open question.

*(Details and the full method design are in sections M-C, M-D and M-E below.)*

---

## 0. Background primer (so the rest reads cleanly)

- **Two sensory routes to the brain from the viscera.** The **vagus** (cranial nerve X) carries visceral afferents whose cell bodies sit in the **nodose** (placode-derived) and **jugular** (neural-crest-derived) ganglia; they enter the brainstem. The **spinal** route uses **dorsal root ganglion (DRG)** neurons entering the spinal cord. Pelvic organs (bladder, colon) use DRG; thoracic/abdominal viscera (lung, heart, stomach, gut) use mostly vagal.
- **Pseudounipolar shape.** DRG and vagal sensory neurons have **one** axon that leaves the soma and splits into a **peripheral** branch (to the organ) and a **central** branch (to the CNS). This matters a lot for your microfluidic idea (Section M-C).
- **Central hub.** Vagal afferents converge on the **nucleus of the solitary tract (NTS)** in the brainstem.
- **~2,300 vagal sensory neurons per side in mice** (Prescott & Liberles 2022). [DOI](https://doi.org/10.1016/j.neuron.2021.12.020)

---

## Q1 — Can one sensory neuron reach two different organs?

**Answer: Yes, but a minority, and usually neighboring organs or a shared border/sphincter — not two distant organs.**

### Detailed review
- **Dichotomizing DRG afferents (pelvis).** Christianson 2007 double-labeled bladder and distal colon: **17%** of labeled neurons (rat) and **21%** (mouse) carried both tracers. Dichotomizing afferents are the proposed substrate for pelvic organ cross-sensitization. [DOI](https://doi.org/10.1016/j.pain.2006.09.023)
- **Functional consequence.** Colitis produces bladder and urethral hypersensitivity (cross-organ sensitization) (Yoshikawa 2015). [DOI](https://doi.org/10.1016/j.neuroscience.2014.08.064) A 2026 study tied colon–bladder dichotomizing neurons to a gut-microbe→serotonin→bladder pathway and showed **DRG hyperexcitability** and relief by blocking colonic 5-HT3a receptors or cutting mesenteric nerves (Sun 2026). [DOI](https://doi.org/10.1038/s12276-026-01720-4)
- **Vagal side.** Nodose neurons can be labeled from both bladder and colon (Herrity 2014, abstract-level). [DOI](https://doi.org/10.1002/cne.23629)
- **Quantitative modern dataset (Zhao 2022, full text read).** Of 4,609 barcode-marked nodose VSNs, **740 (16.1%) carried two organ barcodes**, and the pairs were **predominantly physically adjacent** organs. Many dual-labeled neurons innervate the **border between two organs** (esophageal or pyloric sphincter), verified by retrograde tracing; barcode leakage was minimal. [DOI](https://doi.org/10.1038/s41586-022-04515-5)
- **Motor-side contrast.** Clonal labeling showed a single vagal-related motor neuron ("ACP") innervates **both heart and lung** (Veerakumar 2022). [DOI](https://doi.org/10.1038/s41586-022-04760-8)
- **Spinal/central integration review** (Qiao 2020). [DOI](https://doi.org/10.1152/ajpgi.00323.2020)

### Open gaps
A clean single-neuron case of branches to **two distant** organs is still missing; most dual-organ cases are neighbors or sphincters. Dual-tracer methods can over-count via leakage (Zhao controlled for this; older work less so).

---

## Q2 — Can the two organ branches carry different proteins? How?

**Answer: not shown directly. The machinery exists (local mRNA sorting + translation). Some proteins are clearly shared. This is the biggest open question and the one your methods target.**

### Sub-questions
- 2a. Protein A only in branch→organ-1, protein B only in branch→organ-2, same neuron?
- 2b. Made **locally** in each branch, or made in soma and **sorted**?
- 2c. **Hard-wired**, or set by the **organ** each branch enters?

### 2a — direct evidence: none found.
No study shows organ-branch-specific protein content in one dual-organ neuron.

### 2b — how it could happen (ranked by evidence)
1. **Local mRNA sorting + local translation (best supported).** The Segal lab profiled DRG **soma, peripheral axon, central axon** separately: thousands of mRNAs are preferentially translated in one compartment, including ion channels and receptors, and RNA-binding proteins **SFPQ and SRSF10** route mRNAs to the peripheral vs. central axon. This is direct proof that one neuron sends different transcripts to different branches (peripheral vs central, not yet organ vs organ). *Preprint; bioRxiv lists it as published in Nat Commun.* Preprint [DOI](https://doi.org/10.1101/2025.02.28.640799); published [DOI](https://doi.org/10.1038/s41467-026-77192-x).
2. **mRNA "zipcodes" + RBPs.** The β-actin 3′UTR is sufficient to localize translation, read by Igf2bp1 (Gaynes 2015). [DOI](https://doi.org/10.1371/journal.pone.0134751)
3. **miRNA gating by an external cue.** miR-182 silences cofilin-1 until a Slit2 cue arrives (Bellon 2017) — an organ-derived cue could gate branch translation. [DOI](https://doi.org/10.1016/j.celrep.2016.12.093)
4. **Target-derived control.** Target NGF shapes which TFs a neuron keeps (Sharma 2020). [DOI](https://doi.org/10.1038/s41586-019-1900-1)

### Counter-evidence
Nav1.7 sits in **both** peripheral and central branches (Black 2012) — so branch-specific proteins would be the exception against a shared-protein background. [DOI](https://doi.org/10.1186/1744-8069-8-82)

### Why this is your opportunity
The compartment-resolved tools (Section M) have never been applied to a **two-organ** neuron. That experiment — compare the molecular content of the two organ branches of one neuron — is unclaimed.

---

## Q3 — How does transcription set electrical activity?

**Answer: TFs set the ion-channel/receptor menu, which sets firing. Proven in some systems; for vagal neurons it is mostly correlation, not yet cause.**

### Detailed review
- **Runx1** controls a large nociceptor channel/receptor battery (TRP thermal channels, ATP/acid/Na⁺ channels, MOR, Mrgprs); knockout gives specific thermal/neuropathic deficits (Chen 2006). [DOI](https://doi.org/10.1016/j.neuron.2005.10.036)
- **Developmental logic.** Neurons begin co-expressing many TFs, then restrict to subtype-specific sets under **target-derived** cues (NGF) (Sharma 2020). [DOI](https://doi.org/10.1038/s41586-019-1900-1) Conceptual frame: terminal selector genes (Hobert 2008). [DOI](https://doi.org/10.1073/pnas.0806070105)
- **Direct TF→excitability (auditory).** Deleting REST raised Kv7.4 and lowered excitability (Zhang 2022). [DOI](https://doi.org/10.7554/eLife.76754)
- **Transcriptome↔current link.** Patch-seq mapped DRG mechano-current signatures one-to-one onto transcriptomic types (Parpaite 2021). [DOI](https://doi.org/10.1016/j.celrep.2021.109914)
- **Vagal: correlation only.** Prox2/Runx3 vagal subtypes are all low-threshold mechanoreceptors but adapt differently (Lowenstein 2023) — identity tracks firing, but causation not shown. [DOI](https://doi.org/10.1016/j.neuron.2023.04.025)
- Catalogs: 11 DRG types (Usoskin 2015, [DOI](https://doi.org/10.1038/nn.3881)); ~18–24 vagal types (Kupari 2019, [DOI](https://doi.org/10.1016/j.celrep.2019.04.096); Egerod 2019, [DOI](https://doi.org/10.1016/j.tins.2019.08.002)). Human bridging review: Lampert 2026. [DOI](https://doi.org/10.1097/j.pain.0000000000004079)

### Open gaps
Few causal TF-manipulation→electrophysiology experiments in vagal neurons; how a TF code yields quantitative firing (threshold, adaptation) is unknown.

---

## Q4 — How are signals from different organs combined?

**Answer: coded on three independent axes (organ / tissue layer / stimulus type), then integrated and sharpened in the NTS.**

### Detailed review
- **Multidimensional coding (Zhao 2022).** VSNs encode (1) organ along the body axis, (2) tissue layer (surface↔lumen), (3) stimulus modality, in separable dimensions; same-modality neurons form functional units across organs. [DOI](https://doi.org/10.1038/s41586-022-04515-5)
- **NTS tuning + convergence (Ran 2022).** Two-photon imaging: individual NTS neurons are organ-tuned and topographically arranged by body position; some mechano- and chemo-inputs from the same organ converge; **local inhibition sharpens** the map (blocking it blurs organ representations). [DOI](https://doi.org/10.1038/s41586-022-05139-5)
- **Convergence anatomy (Bassi 2022).** Afferents from different organs make close appositions on the **same** NTS neuron; each afferent distributes to multiple second-order neurons; viscerosensory info is spread widely in the NTS. [DOI](https://doi.org/10.1002/cne.25398)
- **Integration over time (Ly 2023).** cNTS PRLH neurons track taste and pace feeding bursts (seconds); GCG neurons track gut stretch and drive long satiety (minutes). [DOI](https://doi.org/10.1038/s41586-023-06758-2)
- **Peripheral transduction (Kaelberer 2018).** Gut neuropod cells form fast glutamatergic synapses onto vagal afferents — integration begins at the organ wall. [DOI](https://doi.org/10.1126/science.aat5236)

---

## Q5 — Do vagal neurons for different organs reach the same brain region?

**Answer: mostly the NTS, with a coarse organ map and heavy convergence. Cardiopulmonary → dorsolateral NTS; GI → medial NTS.**

### Detailed review (Zhao 2022, full text)
All 11 traced vagal pathways projected to **multiple** NTS subregions; most subregions received **convergent** input from many pathways. Lung/heart → dorsolateral NTS; all GI organs → medial NTS with indistinguishable patterns. Pathway-specific tracing did **not** sharpen the map — convergence is real. [DOI](https://doi.org/10.1038/s41586-022-04515-5) Within one organ, function still splits targets: two lung types (P2ry1 vs Npy2r) hit **different** brainstem targets (Chang 2015). [DOI](https://doi.org/10.1016/j.cell.2015.03.022) Central inhibition refines organ maps (Ran 2022). [DOI](https://doi.org/10.1038/s41586-022-05139-5)

---

## Q6 — How are afferent input, brain region, and efferent output matched per organ?

**Answer: a few circuits traced end to end. Output side = labeled lines; input side = mixing. No full organ-by-organ map.**

| Circuit | Sensory in | Brain node | Output | Source |
|---|---|---|---|---|
| Baro- vs dive reflex | blood pressure / nasal water | nucleus ambiguus ACV vs ACP | heart only / heart+lung | Veerakumar 2022 [DOI](https://doi.org/10.1038/s41586-022-04760-8) |
| Gastric | — | DMV, 7 motor subtypes | 2 → glandular stomach, ACh vs NO enteric neurons | Tao 2021 [DOI](https://doi.org/10.1016/j.neuron.2021.05.004) |
| Cough | lung chemo/mechano VSNs | NTS Tac1 | expiratory motor | Gannot 2024 [DOI](https://doi.org/10.1038/s41593-024-01712-5) |
| Airway protection | throat P2RY1 (~100) | brainstem | apnea, swallow, fold closure | Prescott 2020 [DOI](https://doi.org/10.1016/j.cell.2020.03.004) |
| Airway closure→gasp | PVALB VSNs | vagal/brainstem | gasp | Schappe 2024 [DOI](https://doi.org/10.1038/s41586-024-07144-2) |
| Lung inflation apnea | Piezo2 VSNs | brainstem | apnea | Nonomura 2017 [DOI](https://doi.org/10.1038/nature20793) |
| Blood volume | cardiac PIEZO2 | brainstem | hemorrhage/posture reflex | Liu 2026 [DOI](https://doi.org/10.1038/s41586-025-10010-4) |
| Baroreceptor | aortic Piezo2 claws | brainstem | baroreflex | Min 2019 [DOI](https://doi.org/10.1016/j.celrep.2019.10.040) |
| Feeding | gut GPR65/GLP1R | brainstem→hypothalamus | satiety/intake | Bai 2019 [DOI](https://doi.org/10.1016/j.cell.2019.10.031); Williams 2016 [DOI](https://doi.org/10.1016/j.cell.2016.05.011) |
| Esophageal motility | Prox2/Runx3 (IGLEs) | brainstem | peristalsis | Lowenstein 2023 [DOI](https://doi.org/10.1016/j.neuron.2023.04.025) |
| Inflammation | cytokine-sensing VSNs | NTS | immune control | Jin 2024 [DOI](https://doi.org/10.1038/s41586-024-07469-y) |

---

## 20-year progress (expanded)

| Period | Tool | Delivered | Anchors |
|---|---|---|---|
| 2005–2014 | Retrograde tracing, electrophysiology, developmental TF genetics | Dichotomizing afferents; reflex physiology; Runx1-type fate control; Brainbow invented | Chen 2006; Christianson 2007; Livet 2007; Black 2012 |
| 2015–2019 | scRNA-seq; Cre access; MAPseq barcoding | Sensory type catalogs (11 DRG; ~18–24 vagal); first genetically-defined organ reflex circuits; neuropod synapse | Usoskin 2015; Williams 2016; Kebschull 2016; Kaelberer 2018; Kupari 2019; Bai 2019 |
| 2020–2022 | Circuit tracing; in vivo imaging; Projection-seq; Patch-seq; single-neuron reconstruction | Full reflex circuits; multidimensional coding; brainstem organ maps; morphology↔transcriptome | Prescott 2020; Tao 2021; Parpaite 2021; Peng 2021; Veerakumar 2022; Zhao 2022; Ran 2022 |
| 2023–2026 | Behavior-linked dynamics; compartment translatomics; neuroimmune circuits | Timescale-separated integration; branch-specific translation; cytokine body-brain circuits | Ly 2023; Lowenstein 2023; Jin 2024; Schappe 2024; Liu 2026; Segal-lab 2025 (preprint) |

---

# METHODS — how to study neurons across organs and their branches

## M-A. Labeling at single-cell resolution (one neuron, one label)

Three strategies:

| Strategy | Mechanism | One color enough? |
|---|---|---|
| Multicolor (Brainbow) | Cre/lox stochastic choice of fluorescent protein → ~90 colors | No |
| Sparse labeling | label few cells, so each is isolated | Yes |
| Molecular barcoding | unique RNA sequence per neuron, read by sequencing | N/A |

- **Brainbow** (Livet 2007). [DOI](https://doi.org/10.1038/nature06293); fly version Hampel 2011 [DOI](https://doi.org/10.1038/nmeth.1566)
- **Sparse + reconstruct**: Silvestri 2013 ([DOI](https://doi.org/10.3791/50696)); scaled to 1,741 single neurons (Peng 2021, [DOI](https://doi.org/10.1038/s41586-021-03941-1)).
- **MAPseq barcoding** (Kebschull 2016, [DOI](https://doi.org/10.1016/j.neuron.2016.07.036); commentary [DOI](https://doi.org/10.1016/j.neuron.2016.08.029)).
- **Vagal-specific**: Projection-seq single-VSN barcoding (Zhao 2022, [DOI](https://doi.org/10.1038/s41586-022-04515-5)); clonal single-neuron labeling (Veerakumar 2022, [DOI](https://doi.org/10.1038/s41586-022-04760-8)). No published Brainbow map of the vagal ganglion exists.

## M-B. Viral tracing and the spread question

Virus injected into one organ can spread three ways: **local spillover** onto adjacent organs (biggest practical risk — heart/esophagus sit next to lung), **blood/lymph** → liver mainly, and **axonal transport** (intended). Zhao 2022 verified leakage was minimal with retrograde AAV and that spillover appears as neighbor/border labeling. [DOI](https://doi.org/10.1038/s41586-022-04515-5) Bassi 2022 used a vagal-afferent-selective retrograde AAV. [DOI](https://doi.org/10.1002/cne.25398) Controls: image neighbors + liver; co-inject visible dye; small volume/slow injection; pick a retrograde serotype; use intersectional virus × Cre. No study quantifies exact lung→heart leak — verify empirically.

## M-C. Compartmented microfluidic culture (your 3-chamber idea)

### What exists
- **The foundational device (Taylor 2005, Nat Methods).** A two-compartment PDMS chip: **soma chamber** and **axon chamber** separated by a barrier crossed by **microgrooves** (~10 µm wide, ~450 µm long). Axons grow through the grooves; the two sides are kept **fluidically isolated** by a small hydrostatic pressure difference. Uses: (i) collect **pure axonal fractions** for biochemistry, (ii) **apply treatments to axons or soma separately**. They showed presynaptic (Syp) but not postsynaptic (Camk2a) mRNA localizes to axons. [DOI](https://doi.org/10.1038/nmeth777)
- **Fabrication protocol** (Park 2006, Nat Protoc): replica-molded PDMS; soluble insults can be localized to one compartment for up to ~20 h per medium change; pure axonal fraction for PCR. [DOI](https://doi.org/10.1038/nprot.2006.316) A current step-by-step with compartmentalization confirmed by retrograde CTB: Moya-Alvarado 2024. [DOI](https://doi.org/10.21769/BioProtoc.4911)
- **Applying DIFFERENT conditions to different compartments — proof it works.** Zahavi 2015 built a microfluidic motoneuron–muscle co-culture and showed GDNF acts **differently on axon vs soma** (local axon growth vs soma survival), and tracked retrograde transport across compartments. This is the clearest demonstration that compartment-specific treatment reveals branch-specific biology. [DOI](https://doi.org/10.1242/jcs.167544)
- **DRG/sensory in these chips** is routine (e.g., viral transport studies; Wang 2020 review of compartmentalized DRG culture). [DOI](https://doi.org/10.3389/fmicb.2020.01470) Soma vs neurite compartments even differ in physiology (pH handling: Vitzthum 2010). [DOI](https://doi.org/10.1039/b918440f)

### Your exact design: soma in the middle, two condition chambers (left/right)
**Status: feasible, but I did not find a published device doing exactly this to compare the two branches of one neuron.** What's published is either (a) **soma one side / axon the other** (2-compartment, Taylor/Xona), or (b) **two cell populations at the ends with a central co-culture/synapse chamber** (e.g., the NMJ device). A **central somal chamber feeding two independent axonal chambers** is a custom PDMS layout (two microgroove barriers, one to the left chamber, one to the right), and nothing in the physics prevents it. That it is not already a standard paradigm is actually a point in favor of novelty for your project.

### The critical caveat for sensory neurons (read this before building)
Vagal and DRG sensory neurons are **pseudounipolar**: in the body, one stem axon splits into a **peripheral** branch (organ) and a **central** branch (CNS). In dissociated culture, neurons regrow neurites that **do not preserve** the in-vivo peripheral-vs-central identity, and they usually grow **multiple** neurites rather than a clean two-branch form. So a 3-chamber chip gives you:
- **What you CAN get:** the soma in the middle, neurites growing left and right, and **two independently controllable terminal environments**. You can ask: does exposing the left neurites to "organ-A conditions" vs the right neurites to "organ-B conditions" produce **different local protein/translation/physiology in each neurite field**? That directly tests the *mechanism* behind Q2 (local, cue-driven branch specialization).
- **What you CANNOT claim without extra work:** that the left neurites are the true "lung branch" and the right are the true "heart branch." Dissociation erases that. To approximate branch identity you would need to **pattern the cues** (e.g., organ-derived factors, target cells, or stiffness) so each chamber mimics one organ, or use an **explant/ex vivo** prep (below) that keeps the native branches.

### A concrete protocol sketch for your Q2 test (in vitro)
1. **Chip:** custom 3-compartment PDMS — central somal chamber, microgroove barriers to a left and a right axonal chamber (grooves ~10 µm × 400–450 µm so only neurites, not somata, cross). Bond to PDL/laminin-coated glass.
2. **Cells:** dissociated mouse nodose/jugular (or DRG) neurons plated in the center. Let neurites cross into both side chambers (3–5 DIV).
3. **Verify isolation:** add a dye or fluorescent CTB to one side; confirm it does not cross (hydrostatic pressure offset), as in Moya-Alvarado 2024.
4. **Differential treatment:** apply condition A (e.g., one organ's factor set, or an agonist, or a translation reporter trigger) to the left chamber, condition B to the right. Keep soma medium neutral.
5. **Readout per chamber:**
   - **Local translation:** puromycin/OPP labeling or a translation reporter restricted to each side; or collect each side's neurite fraction for RNA-seq / ribosome profiling (as Taylor 2005 did for axonal fractions).
   - **Protein localization:** immunostain each neurite field for candidate channels/receptors (e.g., 5-HT3a, TRPV1, Piezo2).
   - **Physiology:** compartment-restricted calcium imaging or local electrophysiology.
6. **Controls:** swap A/B sides (rule out geometry bias); device-geometry/nutrient controls matter — Dixon 2019 showed small layout changes alter nutrient transport and neuron health, so validate your specific design. [DOI](https://doi.org/10.1016/j.neulet.2019.03.025)

### Has anyone used these chips to study transcription or protein polarity?
Yes — but only in the **soma-vs-axon** (one-axon) form, never the two-axonal-fields comparison.
- **Transcription/mRNA:** Taylor 2005 showed polarized mRNA (Syp in axons, not Camk2a). [DOI](https://doi.org/10.1038/nmeth777) Taylor 2009 purified mRNA from pure CNS axons (>300 transcripts; uninjured vs regenerating). [DOI](https://doi.org/10.1523/JNEUROSCI.6130-08.2009) **Axon-seq** (Nijssen 2018) coupled the chip to RNA-seq: axonal transcriptome is distinct from soma (3,500–5,000 vs >15,000 transcripts), axons carry transcription-factor mRNAs, and it flagged **soma contamination** as the key pitfall. [DOI](https://doi.org/10.1016/j.stemcr.2018.11.005)
- **Protein polarity:** the device was built to collect pure axonal fractions for biochemistry (Park 2006, [DOI](https://doi.org/10.1038/nprot.2006.316)); dynamic-SILAC proteomics in such chips has measured axon-specific synthesis and soma↔axon exchange (human iPSC neurons; not re-verified here).
- **Still unclaimed:** applying these transcription/protein readouts to **branch A vs branch B** of the same neuron instead of soma vs axon. Carry over the contamination controls, doubled.

## M-D. The in vivo / ex vivo equivalent — orientation

You cannot physically separate a neuron's two branches in a living animal. Instead the field manipulates **each terminal field separately** and reads out centrally or at the soma:

1. **Identify the dual-organ neurons first** — dual retrograde tracing or intersectional genetics (Christianson 2007; Zhao 2022; Sun 2026).
2. **Stimulate one organ, record the neuron.** Infuse/stretch/drug **one organ** while imaging the **vagal ganglion** (in vivo GCaMP) or the **NTS** — this is exactly how Williams 2016, Zhao 2022, and Ran 2022 read organ-specific responses at the cell body / central terminal. [DOI](https://doi.org/10.1016/j.cell.2016.05.011); [DOI](https://doi.org/10.1038/s41586-022-04515-5); [DOI](https://doi.org/10.1038/s41586-022-05139-5)
3. **Compartment-restricted molecular readout in vivo.** TRAP or spatial transcriptomics/translatomics of the **peripheral terminal in organ A vs organ B vs the central terminal** — the in-animal version of the Segal-lab compartment translatome. [DOI](https://doi.org/10.1101/2025.02.28.640799)
4. **Branch-selective manipulation.** Apply agonist/optogenetics/chemogenetics to one organ's terminals (organ-targeted AAV) while measuring the other branch's output or the reflex — the logic of the labeled-line circuit papers (Prescott 2020; Tao 2021). [DOI](https://doi.org/10.1016/j.cell.2020.03.004); [DOI](https://doi.org/10.1016/j.neuron.2021.05.004)
5. **Ex vivo "nerve-in-a-dish" (closest analog to your chip).** Keep the ganglion with its native peripheral nerve branch(es) and central branch in an organ bath with **separately perfused compartments** (classic for aortic/vagal baroreceptor and gut–nodose preparations). This preserves the real peripheral/central branches that dissociation destroys, and lets you bathe each branch in different solutions — the in-vivo-faithful version of your 3-chamber idea.

**Bottom line on your idea:** the 3-chamber chip is a strong, buildable tool to test the *mechanism* of branch-specific biology (local, cue-driven specialization), and compartment-specific treatment has a clear precedent (Taylor 2005; Zahavi 2015). Its weakness for sensory neurons is that dissociation erases true peripheral/central branch identity — so pair it with an **ex vivo native-branch prep** and **in vivo terminal-field manipulation** to claim organ-branch specificity.

## M-E. Studying branch-specific transcription and protein IN VIVO — 20-year methods review

**Key point: in vivo you cannot physically isolate a neuron's two branches, so branch specificity comes from three combined moves — (1) genetically/anatomically restrict the tool to the right neurons, (2) collect each terminal field separately (organ tissue vs brainstem), (3) read transcription or protein from each. All enabling methods are <20 years old.**

### Toolkit by what it reads

| Readout | Method | Landmark | What it gives |
|---|---|---|---|
| Transcription (cell-type) | TRAP / RiboTag — HA-tagged ribosomes, Cre-dependent, IP ribosome-bound mRNA | Sanz 2009 (RiboTag) [DOI](https://doi.org/10.1073/pnas.0907143106) | Translatome in intact tissue |
| Transcription (by branch) | axon-TRAP-RiboTag — microdissect axon/terminal field, IP there | Shigeoka 2016 (retinal axon terminals in vivo) [DOI](https://doi.org/10.1016/j.cell.2016.05.029) | **Compartment translatome in vivo** — direct analog of the chip |
| Transcription (by organ) | Projection-seq — retrograde organ barcoding + scRNA-seq | Zhao 2022 [DOI](https://doi.org/10.1038/s41586-022-04515-5) | Which transcriptome ↔ which organ projection (soma-level) |
| Transcription (spatial) | RNAscope / smFISH / spatial-omics on organ terminals, ganglion, NTS | Zhao 2022 (calcium-imaging-guided spatial transcriptomics + RNAscope HiPlex) [DOI](https://doi.org/10.1038/s41586-022-04515-5) | mRNA location in situ, no dissection |
| Protein (by compartment) | In vivo proximity labeling — TurboID/BioID/APEX, incl. cell-surface & Split-TurboID; biotinylate local proteins, dissect field, streptavidin-MS | iBioID in vivo: Spence/Uezu 2019 [DOI](https://doi.org/10.1038/s41467-019-08288-w); surface & Split-TurboID: Takano & Soderling 2021 [DOI](https://doi.org/10.1016/j.neures.2021.05.002) | **Terminal proteome incl. surface proteins** — fits the "surface protein A vs B" question |
| Compartment translatome (peripheral vs central) | TRAP by branch in sensory neurons | Segal lab 2025 (preprint) [DOI](https://doi.org/10.1101/2025.02.28.640799) | Peripheral- vs central-branch programs |
| Function | In vivo ganglion GCaMP while stimulating one organ; NTS two-photon imaging | Williams 2016 [DOI](https://doi.org/10.1016/j.cell.2016.05.011); Ran 2022 [DOI](https://doi.org/10.1038/s41586-022-05139-5) | Whether the two branches respond to different organ stimuli |
| Branch-selective targeting | Organ-restricted retrograde AAV × Cre (intersectional) | Bassi 2022 [DOI](https://doi.org/10.1002/cne.25398) | Restricts any tool above to the right neurons |

### The concrete in vivo experiment (analog of the 3-chamber chip)
1. **Target** the neurons: organ-restricted retrograde AAV into organ A and organ B, or an intersectional Cre.
2. **Transcription:** cross in RiboTag; microdissect the peripheral terminal field in organ A, in organ B, and the central NTS terminal; IP ribosome-bound mRNA from each (axon-TRAP proven in vivo by Shigeoka 2016).
3. **Protein:** express surface-TurboID / Split-TurboID in the same neurons; biotinylate; dissect each terminal field; streptavidin pulldown + MS → surface proteome per branch.
4. **In situ confirm:** RNAscope / spatial-omics on organ-A terminal, organ-B terminal, and ganglion.
5. **Function:** in vivo ganglion GCaMP while stimulating organ A vs B, to tie molecules to firing.

### 20-year arc of the enabling methods
- **2008–2009:** TRAP / RiboTag → first in vivo cell-type translatomes (Sanz 2009).
- **2016:** Shigeoka extends TRAP to the axon → first compartment translatome in a live mammal.
- **2016–2019:** in vivo proximity proteomics matures (iBioID; Spence/Uezu 2019).
- **2020–2022:** organ-resolved in vivo profiling (Projection-seq, Zhao 2022); cell-surface / Split-TurboID in vivo (Takano 2021); NTS in vivo imaging (Ran 2022); spatial transcriptomics routine.
- **2023–2026:** peripheral-vs-central compartment translatome of sensory neurons (Segal lab).

### Honest limits in vivo
- **Population-level, not single-neuron:** TRAP and proximity labeling read all targeted terminals in that tissue; pair with sparse labeling for single-cell resolution.
- **Branch identity:** the clean in vivo split is **peripheral (organ) vs central (NTS)**, easy to separate by tissue. A neuron reaching **two organs** has two peripheral collaterals — dissect organ-A vs organ-B tissue, but yields are low (sparse terminals in a large organ).
- **Contamination** between the dissected field and surrounding cells is the main artifact (the same purity problem as the chip) — always run non-targeted controls.

---

## Neuron counts (total and per organ)

- **Total: ~2,300 vagal sensory neurons per side in mice** (Prescott & Liberles 2022). Caveat: adult mice have a fused nodose–petrosal–jugular superganglion, so counts depend on delimitation. [DOI](https://doi.org/10.1016/j.neuron.2021.12.020)

**No validated absolute per-organ count exists.** Relative proportions from Zhao 2022 (3,539 single-barcode nodose VSNs, pooled, ~30% capture, efficiency-biased): [DOI](https://doi.org/10.1038/s41586-022-04515-5)

| Organ | Single-barcode VSNs | Share of labeled pool |
|---|---|---|
| Stomach | 1,166 | 32.9% |
| Lung | 855 | 24.2% |
| Esophagus | 595 | 16.8% |
| Pancreas | 356 | 10.1% |
| Colon | 280 | 7.9% |
| Heart | 177 | 5.0% |
| Duodenum | 110 | 3.1% |

Ranking is the usable message: **gut (mostly stomach) > lung > esophagus ≫ heart ≈ duodenum.** These are **not** absolute per-side counts (partial capture, efficiency bias, pooled, jugular + many organs excluded). Absolute counts exist only for narrow types: airway stretch receptors ~90; throat P2RY1 ~100; ~10–160 neurons per transcriptomic type (Prescott 2020; Prescott & Liberles 2022).

---

## Where you could contribute (ranked)

1. **Q2 branch-specific proteins** — compartment translatome/proteome of a dual-organ neuron's two branches (in vitro chip + ex vivo native-branch prep + in vivo TRAP). Clearest open gap.
2. **Causal TF→firing in vagal neurons** (Q3) — manipulate a subtype TF, measure firing.
3. **Absolute per-organ neuron counts** with efficiency controls (Q1/counts).

---

## References (all via PubMed; DOIs linked)

1. Chen et al. 2006, *Neuron*. [DOI](https://doi.org/10.1016/j.neuron.2005.10.036)
2. Christianson et al. 2007, *Pain*. [DOI](https://doi.org/10.1016/j.pain.2006.09.023)
3. Hobert 2008, *PNAS*. [DOI](https://doi.org/10.1073/pnas.0806070105)
4. Black et al. 2012, *Mol Pain*. [DOI](https://doi.org/10.1186/1744-8069-8-82)
5. Herrity et al. 2014, *J Comp Neurol*. [DOI](https://doi.org/10.1002/cne.23629)
6. Usoskin et al. 2015, *Nat Neurosci*. [DOI](https://doi.org/10.1038/nn.3881)
7. Gaynes et al. 2015, *PLoS One*. [DOI](https://doi.org/10.1371/journal.pone.0134751)
8. Yoshikawa et al. 2015, *Neuroscience*. [DOI](https://doi.org/10.1016/j.neuroscience.2014.08.064)
9. Chang et al. 2015, *Cell*. [DOI](https://doi.org/10.1016/j.cell.2015.03.022)
10. Williams et al. 2016, *Cell*. [DOI](https://doi.org/10.1016/j.cell.2016.05.011)
11. Bellon et al. 2017, *Cell Rep*. [DOI](https://doi.org/10.1016/j.celrep.2016.12.093)
12. Nonomura et al. 2017, *Nature*. [DOI](https://doi.org/10.1038/nature20793)
13. Kaelberer et al. 2018, *Science*. [DOI](https://doi.org/10.1126/science.aat5236)
14. Kupari et al. 2019, *Cell Rep*. [DOI](https://doi.org/10.1016/j.celrep.2019.04.096)
15. Egerod et al. 2019, *Trends Neurosci*. [DOI](https://doi.org/10.1016/j.tins.2019.08.002)
16. Bai et al. 2019, *Cell*. [DOI](https://doi.org/10.1016/j.cell.2019.10.031)
17. Min et al. 2019, *Cell Rep*. [DOI](https://doi.org/10.1016/j.celrep.2019.10.040)
18. Sharma et al. 2020, *Nature*. [DOI](https://doi.org/10.1038/s41586-019-1900-1)
19. Prescott et al. 2020, *Cell*. [DOI](https://doi.org/10.1016/j.cell.2020.03.004)
20. Qiao et al. 2020, *Am J Physiol GI Liver Physiol*. [DOI](https://doi.org/10.1152/ajpgi.00323.2020)
21. Tao et al. 2021, *Neuron*. [DOI](https://doi.org/10.1016/j.neuron.2021.05.004)
22. Parpaite et al. 2021, *Cell Rep*. [DOI](https://doi.org/10.1016/j.celrep.2021.109914)
23. Prescott & Liberles 2022, *Neuron*. [DOI](https://doi.org/10.1016/j.neuron.2021.12.020)
24. Veerakumar et al. 2022, *Nature*. [DOI](https://doi.org/10.1038/s41586-022-04760-8)
25. Zhao et al. 2022, *Nature*. [DOI](https://doi.org/10.1038/s41586-022-04515-5)
26. Ran et al. 2022, *Nature*. [DOI](https://doi.org/10.1038/s41586-022-05139-5)
27. Zhang et al. 2022, *eLife*. [DOI](https://doi.org/10.7554/eLife.76754)
28. Bassi et al. 2022, *J Comp Neurol*. [DOI](https://doi.org/10.1002/cne.25398)
29. Shiers et al. 2023, *bioRxiv* (preprint). [DOI](https://doi.org/10.1101/2023.02.04.527110)
30. Lowenstein et al. 2023, *Neuron*. [DOI](https://doi.org/10.1016/j.neuron.2023.04.025)
31. Ly et al. 2023, *Nature*. [DOI](https://doi.org/10.1038/s41586-023-06758-2)
32. Gannot et al. 2024, *Nat Neurosci*. [DOI](https://doi.org/10.1038/s41593-024-01712-5)
33. Jin et al. 2024, *Nature*. [DOI](https://doi.org/10.1038/s41586-024-07469-y)
34. Schappe et al. 2024, *Nature*. [DOI](https://doi.org/10.1038/s41586-024-07144-2)
35. Segal lab (Silagi et al.) 2025, *bioRxiv* (preprint; published Nat Commun). [DOI](https://doi.org/10.1101/2025.02.28.640799) / [DOI](https://doi.org/10.1038/s41467-026-77192-x)
36. Lampert et al. 2026, *Pain*. [DOI](https://doi.org/10.1097/j.pain.0000000000004079)
37. Sun et al. 2026, *Exp Mol Med*. [DOI](https://doi.org/10.1038/s12276-026-01720-4)
38. Liu et al. 2026, *Nature*. [DOI](https://doi.org/10.1038/s41586-025-10010-4)
39. Livet et al. 2007, *Nature* (Brainbow). [DOI](https://doi.org/10.1038/nature06293)
40. Hampel et al. 2011, *Nat Methods* (Drosophila Brainbow). [DOI](https://doi.org/10.1038/nmeth.1566)
41. Silvestri et al. 2013, *J Vis Exp*. [DOI](https://doi.org/10.3791/50696)
42. Kebschull et al. 2016, *Neuron* (MAPseq). [DOI](https://doi.org/10.1016/j.neuron.2016.07.036); commentary [DOI](https://doi.org/10.1016/j.neuron.2016.08.029)
43. Peng et al. 2021, *Nature* (single-neuron morphology). [DOI](https://doi.org/10.1038/s41586-021-03941-1)
44. Taylor et al. 2005, *Nat Methods* (microfluidic axon platform). [DOI](https://doi.org/10.1038/nmeth777)
45. Park et al. 2006, *Nat Protoc* (microfluidic protocol). [DOI](https://doi.org/10.1038/nprot.2006.316)
46. Zahavi et al. 2015, *J Cell Sci* (compartmented NMJ, local GDNF). [DOI](https://doi.org/10.1242/jcs.167544)
47. Dixon et al. 2019, *Neurosci Lett* (device geometry/nutrient transport). [DOI](https://doi.org/10.1016/j.neulet.2019.03.025)
48. Moya-Alvarado et al. 2024, *Bio-protocol* (compartmentalized culture protocol). [DOI](https://doi.org/10.21769/BioProtoc.4911)
49. Wang et al. 2020, *Front Microbiol* (compartmentalized DRG culture review). [DOI](https://doi.org/10.3389/fmicb.2020.01470)
50. Vitzthum et al. 2010, *Integr Biol* (soma vs neurite compartment physiology). [DOI](https://doi.org/10.1039/b918440f)
51. Taylor et al. 2009, *J Neurosci* (axonal mRNA in CNS axons via microfluidic chip). [DOI](https://doi.org/10.1523/JNEUROSCI.6130-08.2009)
52. Nijssen et al. 2018, *Stem Cell Reports* (Axon-seq: axonal transcriptome via microfluidics). [DOI](https://doi.org/10.1016/j.stemcr.2018.11.005)
53. Sanz et al. 2009, *PNAS* (RiboTag). [DOI](https://doi.org/10.1073/pnas.0907143106)
54. Shigeoka et al. 2016, *Cell* (axon-TRAP-RiboTag, in vivo axonal translatome). [DOI](https://doi.org/10.1016/j.cell.2016.05.029)
55. Spence, Uezu et al. 2019, *Nat Commun* (in vivo iBioID synaptic proteome). [DOI](https://doi.org/10.1038/s41467-019-08288-w)
56. Takano & Soderling 2021, *Neurosci Res* (in vivo cell-surface / Split-TurboID proximity labeling). [DOI](https://doi.org/10.1016/j.neures.2021.05.002)

*Attribution: content drawn from articles retrieved via PubMed; cite PubMed and the DOIs when reusing.*
