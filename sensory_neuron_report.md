# Sensory neurons across organs: a six-question report and 20-year review

**Scope.** Six questions about sensory neurons (mainly visceral: vagal and dorsal root ganglion / DRG), how one neuron can serve two organs, whether its branches differ molecularly, how transcription sets firing, how the brain integrates organ signals, and how input–brain–output are matched per organ.

**Method.** All primary claims below come from PubMed. Each source is cited with its DOI as a link. I checked every abstract and read the full text of the two most central papers (Zhao 2022; the Segal-lab translatome preprint). Where a claim rests only on an abstract, I say so. Preprints are flagged as not peer reviewed.

**Two honesty notes up front:**
- Most of this work is **mouse**. Human data are thin and I flag them where they exist.
- **Question 2 (different proteins in the two organ branches of one neuron) has no direct positive evidence.** That is a real gap, not an oversight. I treat it as a mechanism question.

---

## Quick answers (one line each)

| # | Question | Short answer |
|---|----------|--------------|
| 1 | One neuron into two organs? | **Yes, but a minority** (~16–21% of labeled neurons), usually neighboring organs or a shared border/sphincter. |
| 2 | Different proteins in the two branches? | **Not shown directly.** The machinery to do it exists (local mRNA sorting + translation); some proteins are clearly *shared* across branches. |
| 3 | Transcription → electrical activity? | **Partly solved.** TFs set the ion-channel repertoire; direct TF→firing proof is strong in some systems, thin for vagal neurons. |
| 4 | How are signals from different organs combined? | Coded on independent axes (organ / tissue layer / modality), then integrated in the NTS with local inhibition sharpening organ tuning. |
| 5 | Vagal neurons for different organs → same brain region? | **Mostly the NTS**, with a coarse map: cardiopulmonary → dorsolateral NTS, gut → medial NTS; heavy convergence within. |
| 6 | Afferent–brain–efferent matched per organ? | A few circuits traced end to end. Output side looks like **labeled lines**; input side **mixes**. No complete organ-by-organ wiring map. |

---

## Question 1 — Can one sensory neuron reach two different organs?

**Key point: yes, this is real, but only a minority of neurons do it, and the two targets are usually close together (neighboring organs or the two sides of a sphincter), not distant organs.**

### What the field shows

**DRG (spinal) side — "dichotomizing afferents".** A single DRG neuron can send one peripheral axon that splits and innervates two pelvic organs.
- Christianson et al. 2007 injected a different retrograde tracer into bladder and distal colon. In rat, **17%** of labeled neurons carried both tracers; in mouse, **21%**. This is the classic anatomical demonstration of dichotomizing pelvic afferents and the proposed substrate for pelvic "cross-organ sensitization." [DOI](https://doi.org/10.1016/j.pain.2006.09.023)
- The same bladder–colon convergence has been extended to function: colitis drives bladder and urethral pain (cross-sensitization) (Yoshikawa 2015). [DOI](https://doi.org/10.1016/j.neuroscience.2014.08.064)
- A 2026 study again identified colon–bladder dichotomizing DRG neurons and tied them to a gut-microbe→serotonin→bladder pathway (Sun 2026). [DOI](https://doi.org/10.1038/s12276-026-01720-4)
- Cross-organ sensitization at the DRG/spinal level is reviewed by Qiao 2020. [DOI](https://doi.org/10.1152/ajpgi.00323.2020)

**Vagal side.** Herrity 2014 found that nodose (vagal) ganglion neurons can be labeled from both bladder and colon, suggesting a non-spinal dual-organ route as well (abstract-level anatomy). [DOI](https://doi.org/10.1002/cne.23629)

**The most quantitative modern dataset — Zhao 2022 (Nature, "Projection-seq").** They barcoded vagal sensory neuron (VSN) projections to **seven organs** at once (esophagus, stomach, duodenum, colon, pancreas, heart, lung). In their full text: **740 of 4,609 VSNs (16.1%) were marked by two organ barcodes.** Crucially, the dual-labeled pairs were **predominantly physically adjacent organs**, not random pairs. They interpret many dual-labeled neurons as innervating the **border zone between two organs** (e.g. the esophageal or pyloric sphincter), and they verified with retrograde tracing that barcode leakage was minimal. [DOI](https://doi.org/10.1038/s41586-022-04515-5)

**For comparison, the motor side is cleaner.** Veerakumar 2022 used clonal (single-neuron) labeling of vagal-related brainstem motor neurons and showed that individual "ACP" neurons innervate **both heart and lung** — a true single-cell, two-organ projection on the efferent side. [DOI](https://doi.org/10.1038/s41586-022-04760-8)

### 20-year progress (Q1)
- **2005–2014 (tracing era):** dual-organ innervation established by double retrograde labeling, mostly in the pelvis (bladder/colon/uterus). Christianson 2007 is the anchor.
- **2015–2021:** functional cross-sensitization models link the anatomy to disease (IBS/overactive bladder overlap).
- **2022–2026 (barcoding era):** Projection-seq quantifies it genome-wide across seven organs and reframes "two organs" as mostly "neighboring organs / shared sphincters," with a molecular identity attached to each pathway.

### Open gaps (Q1)
- A clean single-neuron demonstration of branches to **two distant** organs (e.g. lung + gut) is still lacking; most dual-organ cases are neighbors or sphincters.
- Dual-tracer methods can overcount if tracer leaks; Zhao 2022 addressed this, older studies less so.

---

## Question 2 — Can the two organ branches carry different proteins? And if so, how?

**Key point: no one has shown protein A only in the organ-1 branch and protein B only in the organ-2 branch of the same neuron. This is the biggest open question of your six. But the cell biology needed to do it exists, so it is testable.**

### Sub-questions worth stating
- **2a.** Does branch→organ-1 hold protein A while branch→organ-2 holds protein B, in the *same* neuron?
- **2b.** If yes, is each protein **made locally in that branch** or **made in the soma and sorted**?
- **2c.** Is the pattern **hard-wired** or **set by the organ** the branch grows into?

### 2a — Direct evidence: none found
I found no study demonstrating organ-branch-specific protein content in a single dual-organ neuron. So 2a is unproven. What exists is strong evidence for the *adjacent* problem: different molecular content in the **peripheral vs. central** branch of one neuron.

### 2b — How it could be achieved (ranked by evidence)

**Mechanism 1 — Local mRNA sorting + local translation (best supported).**
Axons translate mRNA on site. The branches can hold different mRNAs and make different proteins locally.
- The Segal lab profiled DRG **soma, peripheral axon, and central axon** separately and found **thousands of mRNAs preferentially translated in one compartment**, including ion channels and receptors. Two RNA-binding proteins, **SFPQ and SRSF10, traffic mRNAs to the peripheral or central axon** respectively. This is the direct proof-of-principle that one neuron routes different transcripts to different branches. *(Preprint — not peer reviewed at posting; bioRxiv lists it as now published in Nat Commun.)* Preprint [DOI](https://doi.org/10.1101/2025.02.28.640799); published [DOI](https://doi.org/10.1038/s41467-026-77192-x).
- mRNAs carry "zipcode" signals (often in the 3′UTR) read by RBPs such as **Igf2bp1** to target local translation; the β-actin 3′UTR is sufficient to localize translation to the growth cone (Gaynes 2015). [DOI](https://doi.org/10.1371/journal.pone.0134751)
- microRNAs can **gate** which mRNA is translated in a branch, reversibly and in response to an external cue — e.g. miR-182 silences cofilin-1 until a Slit2 cue arrives (Bellon 2017). An organ-derived cue could, in principle, do the same. [DOI](https://doi.org/10.1016/j.celrep.2016.12.093)

**Mechanism 2 — Target-derived control (plausible, indirect).**
The organ a branch enters supplies signals that switch on different local programs. Target-derived NGF already shapes which transcription factors a sensory neuron keeps (Sharma 2020, see Q3). [DOI](https://doi.org/10.1038/s41586-019-1900-1) Cue-driven local translation (Slit2/miR-182 above) shows the same logic at the branch tip.

**Mechanism 3 — Soma-made protein, selectively captured/retained at one branch (weakest).**
No clean dual-branch demonstration in sensory neurons. Treat as a hypothesis.

### Counter-evidence (important)
Some proteins are **not** sorted. Nav1.7 sits in **both** the peripheral skin terminals and the central dorsal-horn terminals of DRG neurons (Black 2012). [DOI](https://doi.org/10.1186/1744-8069-8-82) Nav1.7 mRNA/protein is even found in central (dorsal-horn) neurons in human cord (Shiers 2023, *preprint*). [DOI](https://doi.org/10.1101/2023.02.04.527110) So any branch-specific protein would be an exception against a background of shared proteins.

A disease-linked hint: Sun 2026 reports colon–bladder neurons sensitized through **colonic 5-HT3a receptors**. [DOI](https://doi.org/10.1038/s12276-026-01720-4) From the abstract I cannot tell whether 5-HT3a sits only on the colon branch. Read the full text before using it as branch-specific evidence.

### 20-year progress (Q2)
- **2005–2012:** branch-level protein work is mostly immunostaining of single channels (e.g. Nav1.7), showing shared distribution.
- **2012–2020:** axonal local translation matures as a field (growth-cone guidance, zipcodes, miRNA gating).
- **2021–2026:** compartment-resolved translatomics (TRAP, spatial) shows peripheral vs. central branches carry different translational programs and names the sorting RBPs. **No one has yet applied this to a two-organ neuron** — that is the experiment your project could do.

### Open gaps (Q2)
- The headline experiment: label one dual-organ neuron, compare the translatome/proteome of its two organ branches.
- Whether disease (cross-sensitization) differentially remodels one branch vs. the other.

---

## Question 3 — How does transcription set a neuron's electrical activity?

**Key point: transcription factors (TFs) set the menu of ion channels and receptors a neuron expresses, which sets its firing. This is well proven for some sensory classes; for vagal neurons it is mostly correlation, not yet cause.**

### What the field shows

**TFs select the ion-channel/receptor repertoire.**
- **Runx1** is the textbook case: in nociceptors it controls TRP thermal channels, ATP-, acid- and Na⁺-gated channels, the opioid receptor MOR, and Mrgpr receptors; losing Runx1 causes specific thermal/neuropathic pain deficits (Chen 2006). [DOI](https://doi.org/10.1016/j.neuron.2005.10.036)
- Subtype identity is built developmentally: neurons start in a **transcriptionally "unspecialized" state co-expressing many TFs, which then become restricted to subtypes**, guided by **target-derived signals like NGF** (Sharma 2020). [DOI](https://doi.org/10.1038/s41586-019-1900-1)
- Conceptual frame: **"terminal selector" TFs** autoregulate and directly drive the battery of terminal-differentiation genes that define a neuron type (Hobert 2008, mostly *C. elegans*). [DOI](https://doi.org/10.1073/pnas.0806070105)

**Direct TF → excitability causation (clearest example is auditory, not vagal).**
- Deleting the transcriptional repressor **REST** raised **Kv7.4** channel levels and **reduced excitability** of auditory neurons, causing hearing loss — a clean TF→channel→firing chain (Zhang 2022). [DOI](https://doi.org/10.7554/eLife.76754)

**Linking transcriptome to measured currents.**
- **Patch-seq** records a neuron's currents, then sequences the same cell. In DRG, mechanically-activated current signatures mapped **one-to-one** onto transcriptomic types; Piezo2 tracked rapidly-adapting currents (Parpaite 2021). [DOI](https://doi.org/10.1016/j.celrep.2021.109914)

**Vagal-specific status: mostly correlation.**
- Prox2/Runx3 vagal subtypes are all low-threshold mechanoreceptors but have **different adaptation properties** (Lowenstein 2023). This links subtype identity to firing behavior, but does **not** show Prox2/Runx3 *causing* the adaptation difference. [DOI](https://doi.org/10.1016/j.neuron.2023.04.025)
- A 2026 review makes the same point for human nociceptors: molecular and functional classifications have evolved in parallel and are only now being bridged (Lampert 2026). [DOI](https://doi.org/10.1097/j.pain.0000000000004079)

### 20-year progress (Q3)
- **2005–2014:** developmental TF genetics (Runx1, Runx3, etc.) define nociceptor/proprioceptor fates and their channel sets.
- **2015 onward:** single-cell RNA-seq produces catalogs — 11 DRG types (Usoskin 2015, [DOI](https://doi.org/10.1038/nn.3881)); ~18–24 vagal types (Kupari 2019, [DOI](https://doi.org/10.1016/j.celrep.2019.04.096); commentary Egerod 2019, [DOI](https://doi.org/10.1016/j.tins.2019.08.002)).
- **2019–2022:** Patch-seq welds transcriptome to physiology.
- **Still open for vagal neurons:** turning correlations into causal TF→firing demonstrations.

### Open gaps (Q3)
- Few causal TF-manipulation→electrophysiology experiments in vagal neurons.
- How a TF code produces the *quantitative* firing (adaptation, threshold) of each subtype.

---

## Question 4 — How does the nervous system combine signals from different organs?

**Key point: the vagal system codes an interoceptive signal on three independent axes — which organ, which tissue layer, which stimulus type — and the brainstem (NTS) then integrates and sharpens these, including some convergence of inputs from the same or different organs.**

### What the field shows

**At the ganglion — multidimensional coding.** Zhao 2022 showed VSNs encode three features in **separable dimensions**: (1) visceral organ (along the body's head-to-tail axis), (2) tissue layer (surface↔lumen), and (3) stimulus modality. Neurons sensing the same modality form "functional units" **across** organs. This lets the system label many parallel pathways combinatorially. [DOI](https://doi.org/10.1038/s41586-022-04515-5)

**At the brainstem — tuning plus convergence.** Ran 2022 did two-photon calcium imaging of the NTS during organ stimulation:
- Individual NTS neurons are **tuned to particular organs** and arranged **topographically by body position**.
- Some **mechanosensory and chemosensory inputs from the same organ converge** on the same NTS neurons.
- **Local inhibition sharpens** the organ map: blocking brainstem inhibition broadened tuning and disorganized the representation. So integration is an active central computation, not just passive wiring. [DOI](https://doi.org/10.1038/s41586-022-05139-5)

**Integration over time.** In the caudal NTS, two cell types read different feedback on different timescales: **PRLH** neurons track taste/oral signals and pace each feeding burst (seconds); **GCG** neurons track gut stretch and drive long satiety (tens of minutes). The brainstem combines mouth and gut feedback in sequence (Ly 2023). [DOI](https://doi.org/10.1038/s41586-023-06758-2)

**Integration starts in the periphery.** Gut enteroendocrine ("neuropod") cells form fast glutamatergic **synapses onto vagal afferents**, connecting lumen to brainstem in one synapse — so some "integration" (transduction + relay) happens at the organ wall (Kaelberer 2018). [DOI](https://doi.org/10.1126/science.aat5236)

**Disease relevance.** Shared afferents plus spinal **neuron–glia–immune** signaling underlie cross-organ sensitization (Qiao 2020 review). [DOI](https://doi.org/10.1152/ajpgi.00323.2020)

### 20-year progress (Q4)
- **2005–2015:** integration inferred from electrophysiology and viscerosensory anatomy; concept of convergence in the NTS and spinal cord.
- **2018:** peripheral synaptic transduction (neuropod cells) rewrites the "hormones only" view of gut sensing.
- **2022:** multidimensional coding (Zhao) and in vivo NTS maps (Ran) give the first systematic, cellular-resolution picture.
- **2023:** timescale-separated integration during behavior (Ly).

### Open gaps (Q4)
- How NTS output neurons read these maps to drive specific reflexes.
- Human interoceptive integration is largely inferential (reviews: Prescott & Liberles 2022, [DOI](https://doi.org/10.1016/j.neuron.2021.12.020); psychiatry-focused Nayok 2023, [DOI](https://doi.org/10.9758/cpn.2023.21.2.252)).

---

## Question 5 — Do vagal neurons for different organs reach the same brain region?

**Key point: yes — they nearly all target the NTS — but within the NTS there is a coarse organ map, and heavy convergence. The main split is cardiopulmonary (dorsolateral NTS) vs. gastrointestinal (medial NTS).**

### What the field shows

**One shared gateway, partial internal map (Zhao 2022, full text).**
- All **11 traced vagal pathways projected to multiple brainstem subregions**, and **most subregions received convergent input from many pathways**.
- The strongest organizing factor is organ along the body axis: **lung and heart pathways → dorsolateral NTS** (a known cardiopulmonary integration zone); **all GI organs → medial NTS** with patterns that are hard to tell apart (a "general GI center").
- Notably, pathway-specific tracing did **not** produce a sharper topographic map — convergence is a real feature, not a tracing artifact. [DOI](https://doi.org/10.1038/s41586-022-04515-5)

**Function-level separation within a single organ.** For the lung, two VSN types with opposite effects on breathing (P2ry1 vs Npy2r) send **long-range projections to different brainstem targets** (Chang 2015) — so "same organ" does not mean "same target," and sorting is by function as well as organ. [DOI](https://doi.org/10.1016/j.cell.2015.03.022)

**Central sharpening.** Ran 2022 (see Q4) shows the NTS refines organ representations beyond what incoming axon sorting alone provides, via local inhibition. [DOI](https://doi.org/10.1038/s41586-022-05139-5)

### 20-year progress (Q5)
- **2005–2014:** classical tracing placed vagal afferents in the NTS with rough viscerotopy, but with much overlap.
- **2015:** genetically defined lung subtypes shown to hit distinct brainstem targets (Chang).
- **2022:** projection barcoding (Zhao) + in vivo NTS imaging (Ran) give the current picture: one shared hub, coarse organ map, strong convergence, central sharpening.

### Open gaps (Q5)
- A full, cell-type-resolved map of which VSN type lands on which NTS output cell.
- Whether the cardiopulmonary/GI split generalizes to immune and endocrine signals.

---

## Question 6 — How are afferent input, brain region, and efferent output matched for each organ?

**Key point: only a handful of circuits are traced end to end. The pattern so far: the motor/output side often uses dedicated "labeled lines" (one cell type, one job), while the sensory/input side mixes and converges. No complete organ-by-organ input→brain→output map exists yet.**

### Circuits traced (near-)completely

| Circuit | Sensory input | Brain node | Motor / output | Source |
|---|---|---|---|---|
| Baroreflex vs. dive reflex | blood pressure / nasal water | nucleus ambiguus: **ACV** vs **ACP** neurons | heart only (ACV) / heart + lung (ACP) | Veerakumar 2022 [DOI](https://doi.org/10.1038/s41586-022-04760-8) |
| Gastric control | — | DMV, 7 motor subtypes | 2 subtypes → glandular stomach, onto ACh vs NO enteric neurons (opposing) | Tao 2021 [DOI](https://doi.org/10.1016/j.neuron.2021.05.004) |
| Cough-like defense | lung chemo/mechano VSNs | NTS **Tac1** neurons | expiratory motor pattern | Gannot 2024 [DOI](https://doi.org/10.1038/s41593-024-01712-5) |
| Airway protection | throat **P2RY1** VSNs (~100 neurons) | brainstem | apnea, vocal-fold closure, swallowing | Prescott 2020 [DOI](https://doi.org/10.1016/j.cell.2020.03.004) |
| Airway closure → gasp | **PVALB** VSNs | vagal/brainstem | gasping reflex | Schappe 2024 [DOI](https://doi.org/10.1038/s41586-024-07144-2) |
| Lung inflation apnea | **Piezo2** VSNs | brainstem | inflation-induced apnea | Nonomura 2017 [DOI](https://doi.org/10.1038/nature20793) |
| Blood volume / posture | cardiac **PIEZO2** VSNs | brainstem | compensatory reflex to hemorrhage/posture | Liu 2026 [DOI](https://doi.org/10.1038/s41586-025-10010-4) |
| Baroreceptor | aortic **Piezo2** "claw" endings | brainstem | baroreflex | Min 2019 [DOI](https://doi.org/10.1016/j.celrep.2019.10.040) |
| Feeding control | gut **GPR65 / GLP1R** VSNs | brainstem → hypothalamic AgRP | satiety / intake | Bai 2019 [DOI](https://doi.org/10.1016/j.cell.2019.10.031); Williams 2016 [DOI](https://doi.org/10.1016/j.cell.2016.05.011) |
| Esophageal motility | **Prox2/Runx3** VSNs (IGLEs) | brainstem | peristalsis | Lowenstein 2023 [DOI](https://doi.org/10.1016/j.neuron.2023.04.025) |
| Body inflammation | cytokine-sensing VSNs | NTS/brainstem | control of peripheral immune response | Jin 2024 [DOI](https://doi.org/10.1038/s41586-024-07469-y) |

### The organizing principle
- **Output = labeled lines.** Tao 2021 (gastric) and Veerakumar 2022 (cardiac/cardiopulmonary) show dedicated motor cell types for specific, even opposing, functions.
- **Input = mixing.** Zhao 2022 and Ran 2022 show convergence and shared hubs on the sensory side.
- So "matching" is not a simple one-wire-per-organ scheme end to end; it is specific output lines reading a partly-mixed, centrally-sharpened sensory map.

### 20-year progress (Q6)
- **2005–2014:** reflex physiology known (baro-, pulmonary, gastric) but without molecular cell identities.
- **2015–2019:** genetic tools name the sensory cell types (P2ry1, Npy2r, GPR65, GLP1R, Piezo2) and tie them to reflexes/behaviors.
- **2020–2026:** full afferent→brain→efferent circuits assembled for a few systems (airway protection, cough, cardiac/dive, gastric, blood volume, inflammation).

### Open gaps (Q6)
- Most organs still lack a complete traced loop.
- How one NTS/brainstem node routes to the correct motor output for each incoming organ signal.

---

## The field in the past 20 years — overall arc

Think of it as four waves. Each wave added a tool, and the tool opened a question.

| Period | Dominant method | What it delivered | Anchor papers |
|---|---|---|---|
| ~2005–2014 | Retrograde tracing, electrophysiology, developmental TF genetics | Dual-organ ("dichotomizing") afferents; reflex physiology; TFs (Runx1) that build sensory fates | Chen 2006; Christianson 2007; Black 2012 |
| 2015–2019 | Single-cell RNA-seq; genetic (Cre) access to subtypes | Catalogs of sensory types (11 DRG; ~18–24 vagal); first genetically-defined organ reflex circuits | Usoskin 2015; Williams 2016; Kupari 2019; Bai 2019; Kaelberer 2018 |
| 2020–2022 | Genetically-guided circuit tracing; in vivo imaging; projection barcoding; Patch-seq | Full reflex circuits; multidimensional coding; brainstem organ maps; transcriptome↔physiology links | Prescott 2020; Tao 2021; Parpaite 2021; Veerakumar 2022; Zhao 2022; Ran 2022 |
| 2023–2026 | Behavior-linked circuit dynamics; subcellular/compartment translatomics; neuroimmune circuits | Timescale-separated integration; branch-specific translational programs; cytokine body-brain circuits | Ly 2023; Lowenstein 2023; Jin 2024; Schappe 2024; Liu 2026; Segal-lab translatome 2025 (preprint) |

**Big-picture shifts over 20 years:**
1. From "the gut talks to the brain only by hormones" to **fast synaptic gut→vagus transduction** (neuropod cells, 2018).
2. From **anatomical types** to **molecular/genetic types** with Cre-driver access (2015 on).
3. From "the vagus is one nerve" to **dozens of genetically defined, organ- and function-specific pathways**.
4. From **whole-ganglion** to **single-cell and now subcellular (branch-level) resolution**.
5. The frontier is now **subcellular** (branch-specific molecules — your Q2) and **causal circuit control** (TF→firing; NTS→motor matching — your Q3 and Q6).

---

## Honest bottom line per question

- **Q1 — solid yes, bounded.** Real but minority; usually neighboring organs/sphincters.
- **Q2 — open.** No direct evidence of branch-specific protein in a dual-organ neuron. Mechanism (local mRNA sorting + translation) is proven for peripheral-vs-central branches and is the testable route. This is where you could make a novel contribution.
- **Q3 — partly solved.** TF→channel repertoire is clear; causal TF→firing is strong in some systems, thin for vagal neurons.
- **Q4 — good progress.** Three-axis coding + NTS integration with active inhibitory sharpening.
- **Q5 — mostly yes.** Shared NTS hub; coarse cardiopulmonary/GI map; heavy convergence.
- **Q6 — few complete loops.** Labeled lines on output, mixing on input; no full organ-by-organ map.

---

## Addendum A — Labeling neurons at single-cell resolution (one neuron, one label)

**Key point: three strategies give "one neuron, one label." In the vagal ganglion this has been done by barcoding and by sparse/clonal labeling, but not yet by a multicolor (Brainbow) map.**

| Strategy | How one neuron is told apart | One color enough? |
|---|---|---|
| Multicolor (Brainbow) | each neighbor a different color | No — needs many colors |
| Sparse labeling | only a few neurons labeled, so each is isolated | Yes |
| Molecular barcoding | each neuron gets a unique RNA sequence | N/A — read by sequencing |

- **Brainbow** (Livet 2007): Cre/lox stochastic choice among fluorescent proteins → ~90 colors; first method to uniquely tag many adjacent neurons. [DOI](https://doi.org/10.1038/nature06293) Fly version: Hampel 2011. [DOI](https://doi.org/10.1038/nmeth.1566)
- **Sparse labeling + reconstruction**: dilute virus / low-dose tamoxifen / *thy1-GFP-M* isolates single cells (Silvestri 2013, [DOI](https://doi.org/10.3791/50696)); scaled to 1,741 fully reconstructed single neurons (Peng 2021, [DOI](https://doi.org/10.1038/s41586-021-03941-1)).
- **Barcoding**: MAPseq gives each neuron a unique RNA barcode read by sequencing (Kebschull 2016, [DOI](https://doi.org/10.1016/j.neuron.2016.07.036); commentary [DOI](https://doi.org/10.1016/j.neuron.2016.08.029)).
- **In the vagal system specifically**: Projection-seq barcodes single VSNs (Zhao 2022, [DOI](https://doi.org/10.1038/s41586-022-04515-5)); clonal labeling showed one motor neuron reaches heart + lung (Veerakumar 2022, [DOI](https://doi.org/10.1038/s41586-022-04760-8)). A Brainbow-style multicolor map of the vagal ganglion — each neuron and its two organ branches a different color — has **not** been published. That is what a Q2 branch-specific experiment would need.

## Addendum B — Does virus injected into one organ spread to neighbors?

**Key point: yes, some spread is possible. The biggest risk is physical spillover onto adjacent thoracic organs (heart, esophagus, thymus), not blood. Blood-borne virus mostly ends up in the liver, and only labels other-organ neurons efficiently with systemic capsids.**

| Route | Where it goes | Main risk |
|---|---|---|
| Local physical spillover | heart, esophagus, thymus, diaphragm (next to lung) | classic vagal-tracing confound: "lung" afferents also look cardiac |
| Vascular/lymphatic → blood | liver first (AAV8/9), then spleen, systemic | off-target local-cell transduction (esp. liver) |
| Axonal transport | nodose → brainstem (intended) | carries any leaked label up too |

Field evidence: Zhao 2022 verified barcode/virus **leakage was minimal** with retrograde AAV, and spillover shows up as neighbor-organ (border) labeling; lumen-delivered virus did not cover bronchial walls, bounding spread. [DOI](https://doi.org/10.1038/s41586-022-04515-5) Bassi 2022 used a vagal-afferent-selective retrograde AAV injected into single or paired organs. [DOI](https://doi.org/10.1002/cne.25398)

Controls: image neighbors + liver for stray signal; co-inject a visible dye; use small volume / slow injection; pick a retrograde serotype (avoid AAV9/PHP.eB if worried about systemic leak); use intersectional virus × Cre; use liver as a leak readout. **No study quantifies exact lung→heart leak — verify empirically.**

## Addendum C — How many vagal sensory neurons, and how many per organ?

**Key point: ~2,300 vagal sensory neurons per side in mice. A validated per-organ absolute count does NOT exist — the best data are relative proportions, biased by labeling efficiency.**

- **Total: ~2,300 per side** in mice (Prescott & Liberles 2022). [DOI](https://doi.org/10.1016/j.neuron.2021.12.020) Caveat: adult mice have a fused nodose–petrosal–jugular superganglion, so counts depend on how it is delimited.

Relative per-organ split from Zhao 2022 Projection-seq (3,539 single-barcode nodose VSNs, **pooled across mice**, only ~30% of VSNs captured, efficiency-biased): [DOI](https://doi.org/10.1038/s41586-022-04515-5)

| Organ | Single-barcode VSNs | Share of labeled pool |
|---|---|---|
| Stomach | 1,166 | 32.9% |
| Lung | 855 | 24.2% |
| Esophagus | 595 | 16.8% |
| Pancreas | 356 | 10.1% |
| Colon | 280 | 7.9% |
| Heart | 177 | 5.0% |
| Duodenum | 110 | 3.1% |

These are **not** absolute per-side counts (partial capture; efficiency bias; pooled; jugular and many organs excluded). Ranking is the usable message: **gut (mostly stomach) > lung > esophagus ≫ heart ≈ duodenum.**

Absolute counts exist only for a few narrow types: airway stretch receptors ~90; throat P2RY1 neurons ~100; ~10–160 neurons per transcriptomic type (Prescott 2020, [DOI](https://doi.org/10.1016/j.cell.2020.03.004); Prescott & Liberles 2022).

## References (all via PubMed; DOIs linked)

1. Chen et al. 2006, *Neuron* — Runx1 determines nociceptor phenotype. [DOI](https://doi.org/10.1016/j.neuron.2005.10.036)
2. Christianson et al. 2007, *Pain* — bladder/colon convergence at the primary afferent. [DOI](https://doi.org/10.1016/j.pain.2006.09.023)
3. Hobert 2008, *PNAS* — terminal selector genes. [DOI](https://doi.org/10.1073/pnas.0806070105)
4. Black et al. 2012, *Mol Pain* — Nav1.7 from peripheral to central terminals. [DOI](https://doi.org/10.1186/1744-8069-8-82)
5. Herrity et al. 2014, *J Comp Neurol* — bladder/colon afferents in nodose ganglia. [DOI](https://doi.org/10.1002/cne.23629)
6. Usoskin et al. 2015, *Nat Neurosci* — 11 DRG sensory types by scRNA-seq. [DOI](https://doi.org/10.1038/nn.3881)
7. Gaynes et al. 2015, *PLoS One* — Igf2bp1 and local translation / β-actin zipcode. [DOI](https://doi.org/10.1371/journal.pone.0134751)
8. Yoshikawa et al. 2015, *Neuroscience* — colon→bladder/urethra cross-sensitization. [DOI](https://doi.org/10.1016/j.neuroscience.2014.08.064)
9. Chang et al. 2015, *Cell* — P2ry1/Npy2r vagal neurons control breathing, distinct brainstem targets. [DOI](https://doi.org/10.1016/j.cell.2015.03.022)
10. Williams et al. 2016, *Cell* — stretch/nutrient gut sensory neurons. [DOI](https://doi.org/10.1016/j.cell.2016.05.011)
11. Bellon et al. 2017, *Cell Rep* — miR-182 gates local translation of a specific mRNA. [DOI](https://doi.org/10.1016/j.celrep.2016.12.093)
12. Nonomura et al. 2017, *Nature* — Piezo2 airway stretch / inflation apnea. [DOI](https://doi.org/10.1038/nature20793)
13. Baral et al. 2018, *Nat Med* — nociceptor neurons modulate lung immunity. [DOI](https://doi.org/10.1038/nm.4501)
14. Kaelberer et al. 2018, *Science* — gut-brain neuropod synaptic circuit. [DOI](https://doi.org/10.1126/science.aat5236)
15. Kupari et al. 2019, *Cell Rep* — atlas of vagal sensory neurons. [DOI](https://doi.org/10.1016/j.celrep.2019.04.096)
16. Egerod et al. 2019, *Trends Neurosci* — commentary on vagal afferent diversity. [DOI](https://doi.org/10.1016/j.tins.2019.08.002)
17. Bai et al. 2019, *Cell* — vagal sensory neurons controlling feeding (GPR65/GLP1R). [DOI](https://doi.org/10.1016/j.cell.2019.10.031)
18. Min et al. 2019, *Cell Rep* — baroreceptor aortic claw endings (Piezo2). [DOI](https://doi.org/10.1016/j.celrep.2019.10.040)
19. Sharma et al. 2020, *Nature* — emergence of transcriptional identity in somatosensory neurons. [DOI](https://doi.org/10.1038/s41586-019-1900-1)
20. Prescott et al. 2020, *Cell* — airway protection program (P2RY1). [DOI](https://doi.org/10.1016/j.cell.2020.03.004)
21. Qiao & colleagues 2020, *Am J Physiol GI Liver Physiol* — cross-organ sensitization review. [DOI](https://doi.org/10.1152/ajpgi.00323.2020)
22. Tao et al. 2021, *Neuron* — labeled-line brain-to-gut vagal motor control. [DOI](https://doi.org/10.1016/j.neuron.2021.05.004)
23. Parpaite et al. 2021, *Cell Rep* — Patch-seq of DRG mechanosensory neurons. [DOI](https://doi.org/10.1016/j.celrep.2021.109914)
24. Prescott & Liberles 2022, *Neuron* — internal senses of the vagus nerve (review). [DOI](https://doi.org/10.1016/j.neuron.2021.12.020)
25. Veerakumar et al. 2022, *Nature* — cardiovascular/cardiopulmonary control circuits (ACV/ACP). [DOI](https://doi.org/10.1038/s41586-022-04760-8)
26. Zhao et al. 2022, *Nature* — multidimensional coding of the vagal interoceptive system (Projection-seq). [DOI](https://doi.org/10.1038/s41586-022-04515-5)
27. Ran et al. 2022, *Nature* — a brainstem map for visceral sensations. [DOI](https://doi.org/10.1038/s41586-022-05139-5)
28. Zhang et al. 2022, *eLife* — REST deficiency, Kv7.4, auditory neuron excitability. [DOI](https://doi.org/10.7554/eLife.76754)
29. Shiers et al. 2023, *bioRxiv* (preprint) — Nav1.7 in human dorsal-horn neurons. [DOI](https://doi.org/10.1101/2023.02.04.527110)
30. Lowenstein et al. 2023, *Neuron* — Prox2/Runx3 vagal neurons, esophageal motility. [DOI](https://doi.org/10.1016/j.neuron.2023.04.025)
31. Ly et al. 2023, *Nature* — sequential oral/visceral feedback to the brainstem. [DOI](https://doi.org/10.1038/s41586-023-06758-2)
32. Berthoud et al. 2024, *Auton Neurosci* — hepatic interoception (review). [DOI](https://doi.org/10.1016/j.autneu.2024.103174)
33. Gannot et al. 2024, *Nat Neurosci* — NTS Tac1 cough-like circuit. [DOI](https://doi.org/10.1038/s41593-024-01712-5)
34. Jin et al. 2024, *Nature* — body-brain circuit regulating inflammation. [DOI](https://doi.org/10.1038/s41586-024-07469-y)
35. Schappe et al. 2024, *Nature* — vagal reflex evoked by airway closure (PVALB). [DOI](https://doi.org/10.1038/s41586-024-07144-2)
36. Nayok et al. 2023, *Clin Psychopharmacol Neurosci* — interoception primer (review). [DOI](https://doi.org/10.9758/cpn.2023.21.2.252)
37. Segal lab (Silagi et al.) 2025, *bioRxiv* (preprint; published Nat Commun) — compartment translatomes and RBP sorting in sensory axons. Preprint [DOI](https://doi.org/10.1101/2025.02.28.640799); published [DOI](https://doi.org/10.1038/s41467-026-77192-x)
38. Almanzar et al. 2025, *Sci Immunol* — vagal TRPV1 neurons in influenza defense. [DOI](https://doi.org/10.1126/sciimmunol.ads6243)
39. Lampert et al. 2026, *Pain* — integrative view of human nociceptor diversity (review). [DOI](https://doi.org/10.1097/j.pain.0000000000004079)
40. Sun et al. 2026, *Exp Mol Med* — gut-bladder dichotomizing neurons, 5-HT3a. [DOI](https://doi.org/10.1038/s12276-026-01720-4)
41. Liu et al. 2026, *Nature* — vagal blood-volume receptors (PIEZO2). [DOI](https://doi.org/10.1038/s41586-025-10010-4)
42. Livet et al. 2007, *Nature* — Brainbow combinatorial fluorescent labeling. [DOI](https://doi.org/10.1038/nature06293)
43. Hampel et al. 2011, *Nat Methods* — Drosophila Brainbow. [DOI](https://doi.org/10.1038/nmeth.1566)
44. Silvestri et al. 2013, *J Vis Exp* — confocal light-sheet imaging of sparse whole-brain labeling. [DOI](https://doi.org/10.3791/50696)
45. Kebschull et al. 2016, *Neuron* — MAPseq single-neuron projection barcoding. [DOI](https://doi.org/10.1016/j.neuron.2016.07.036); commentary Yonehara & Roska 2016 [DOI](https://doi.org/10.1016/j.neuron.2016.08.029)
46. Peng et al. 2021, *Nature* — morphological diversity of single neurons (sparse labeling + reconstruction). [DOI](https://doi.org/10.1038/s41586-021-03941-1)
47. Bassi et al. 2022, *J Comp Neurol* — vagal afferent projections from different organs to the NTS (retrograde AAV). [DOI](https://doi.org/10.1002/cne.25398)

*Attribution: the content above is drawn from articles retrieved via PubMed; cite PubMed and the DOIs when reusing.*
