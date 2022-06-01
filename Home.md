<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [About](#about)
- [Overview and basic concepts](#overview-and-basic-concepts)
  - [Advantages and drawbacks of solid chemopreservation compared to cryonics and vitrifixation](#advantages-and-drawbacks-of-solid-chemopreservation-compared-to-cryonics-and-vitrifixation)
  - [Currently available options](#currently-available-options)
  - [Summary: feasibility, main concerns, most promising techniques](#summary-feasibility-main-concerns-most-promising-techniques)
    - [The membrane lipid conundrum: should we insist on preserving them?](#the-membrane-lipid-conundrum-should-we-insist-on-preserving-them)
    - [What about nucleic acids?](#what-about-nucleic-acids)
    - [The extracellular space and the extracellular matrix](#the-extracellular-space-and-the-extracellular-matrix)
      - [The extracellular space](#the-extracellular-space)
      - [The extracellular matrix](#the-extracellular-matrix)
    - [Chosen candidate preservation techniques, so far](#chosen-candidate-preservation-techniques-so-far)
    - [Fixation](#fixation)
    - [Hydrogel-based protection](#hydrogel-based-protection)
    - [Infiltration](#infiltration)
    - [Solidification](#solidification)
    - [Coating](#coating)
    - [Packaging](#packaging)
    - [Graphical summary](#graphical-summary)
- [Relevant research topics](#relevant-research-topics)
  - [Fixatives](#fixatives)
  - [Perfusion fixation](#perfusion-fixation)
  - [Immersion fixation](#immersion-fixation)
    - [Evidence for the adequacy of immersion fixation](#evidence-for-the-adequacy-of-immersion-fixation)
    - [Evidence against the adequacy of immersion fixation](#evidence-against-the-adequacy-of-immersion-fixation)
  - [Vapor fixation](#vapor-fixation)
  - [Formaldehyde hyperbaric fixation](#formaldehyde-hyperbaric-fixation)
  - [Postfixation and heavy metal staining for electron microscopy](#postfixation-and-heavy-metal-staining-for-electron-microscopy)
  - [Freeze drying](#freeze-drying)
  - [Vacuum drying](#vacuum-drying)
  - [Freeze substitution](#freeze-substitution)
  - [High hydrostatic pressure for faster formaldehyde diffusion and lower fixation temperatures](#high-hydrostatic-pressure-for-faster-formaldehyde-diffusion-and-lower-fixation-temperatures)
  - [Convection-enhanced delivery](#convection-enhanced-delivery)
  - [Ultrasound-accelerated fixation](#ultrasound-accelerated-fixation)
  - [Embedding](#embedding)
    - [Protective hydrogel](#protective-hydrogel)
    - [Resin embedding](#resin-embedding)
    - [Paraffin embedding](#paraffin-embedding)
    - [Sugar mixture embedding](#sugar-mixture-embedding)
    - [PEG (polyethylene glycol, AKA carbowax, macrogol) embedding](#peg-polyethylene-glycol-aka-carbowax-macrogol-embedding)
  - [Slicing](#slicing)
  - [Microscopy](#microscopy)
    - [In vivo staining](#in-vivo-staining)
    - [Tissue clearing](#tissue-clearing)
    - [Expansion microscopy](#expansion-microscopy)
- [Resources](#resources)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

**Welcome to the chemopreservation wiki!**

# About
This wiki is intended as a compendium of everything related to **chemopreservation**, that is, chemical preservation of either whole human beings or human brains at room temperature with enough quality to discern every ultrastructural detail of neurons that may play a role in encoding long-term memory and personality. In other words, techniques that can accomplish the goals of cryonics without the need for low temperatures.

The term **"room temperature ultrastasis"** , short for **"room temperature ultrastructural biostasis"**, is proposed as a synonym for **chemopreservation**. The more concrete (and concise) term **"solid ultrastasis"** is another name for **solid chemopreservation**, the main focus of this wiki. See the next section, (**Overview and basic concepts**) for more details on classification and naming.

# Overview and basic concepts

It seems reasonable to start by defining some concepts, in order to situate **chemopreservation** in its proper context and compare it with competing techniques like **cryonics**, **vitrifixation** and so on. The criteria for naming and classification are:

* Mention any synonyms in widespread use so people can use the one they prefer without confusion.
* By default, follow established convention regarding terms and their meanings. Keep de novo terms to a minimum. Add a qualifier to an established term instead. If a de novo term seems advisable, consider adding also the qualified established term as a synonym. 
* Make terms as short and concise as possible while avoiding confusion.
* Prefer obvious, descriptive and evocative terms.
* Try to avoid empty classes and classes with a single subclass (unless they are already in widespead use), even if that means having to modify the taxonomy as new techniques emerge.
* Start the taxonomy with the distinctions of more practical importance.

In that spirit, for instance, **cryonics** is synonymous with "viability-oriented cryogenic ultrastasis", where "ultrastasis" is a de novo term which is short for "ultrastructural biostasis", which in turn is based on the established, more general term "biostasis", plus the qualifier "ultrastructural", because it's a kind of one-way biostasis where ultrastructure preservation is considered the main success metric. But since every seriously proposed kind of "one-way biostasis" does that, we don't define "one-way biostasis" as a superclass of "ultrastructural biostasis". Instead, we add it as a synomym. The "viability-oriented" qualifier sets cryonics apart from **vitrifixation**, as some cryonicists prefer. In turn, some have insisted on the importance of distinguishing vitrifixation in general from **ASC (aldehyde-stabilized cryopreservation)**, which is a concrete, well-defined vitrifixation protocol, even though no other protocols have been named. Here we follow convention and the expectation that other protocols better adapted to a biostasis setting will be proposed in due time. 

**Chemopreservation** is synonymous with **room-temperature ultrastasis**. Its solid form, **solid chemopreservation**, is called **"solid ultrastasis"**. There's no need to qualify it as "room temperature", because the only other proposed form of solid ultrastasis is **cryogenic ultrastasis**. In a similar way, the term **refrigerated liquid storage** is synonymous with **refrigerated ultrastasis** because no solid refrigerated ultrastasis has been proposed.


**Taxonomy:**

* **Biostasis**
  * Fully reversible biostasis
  * **Ultrastasis** (AKA ultrastructural biostasis, brain preservation, one-way biostasis)
    * Cryogenic ultrastasis
      * Viability-oriented cryogenic ultrastasis (AKA **cryonics**)
      * Information-oriented cryogenic ultrastasis (AKA **vitrifixation**)
        * **ASC**
    * Refrigerated ultrastasis (AKA **refrigerated liquid storage**)
    * Room temperature ultrastasis (AKA **chemopreservation**)
      * Liquid ultrastasis (AKA "room temperature liquid storage", "liquid chemopreservation")
      * **Solid ultrastasis** (AKA solid chemopreservation)
     

**Definitions:**

* **Biostasis:** long-lasting interruption of biological processes so that an organism can wait for more favorable conditions. It exists **naturally** in some small animals and its **artificial** development for humans is the goal of cryonics and related procedures. The artificial version can be **fully reversible** or **one-way**.

* **Fully reversible biostasis:** an artificial biostasis procedure with a working method to bring the subject back to active life. Obviously this would be ideal, but it's far from being available at the moment.


* **Ultrastasis (AKA ultrastructural biostasis, brain preservation, one-way biostasis )**: A procedure that aims to ensure long-term preservation of (at least) the human brain, including the ultrastructural details which encode long-term memory and personality according to established neuroscience, in the hope that some future technology will be able to repair the damage and revive the patient. Proponents may disagree on what constitutes a successful revival (what kinds and degrees of amnesia, if any, are acceptable? Is direct mind uploading acceptable?, etc ) but revival is always the goal.

* **Cryogenic ultrastasis:** ultrastasis based on the use of [cryogenic](https://en.wikipedia.org/wiki/Cryogenics) temperatures. Cryoprotectants and other chemicals can play a role, but cryogenic temperatures are necessary. 


* **Viability-oriented cryogenic ultrastasis (AKA cryonics)**: a kind of **cryogenic ultrastasis** where any addition of chemicals or other treatments seeks to minimize the damage caused by such temperatures, taking cellular viability as an important criterion to judge damage. Since the tissues are not chemically fixed, and some ice crystal formation is sometimes allowed, this procedure in its current form **assumes uninterrupted storage** at cryogenic temperatures. It's worth emphasizing that long before autolysis and putrefaction become a concern, **raising the temperature may lead to melting and mixing of damaged tissues**, and even before that, to **recrystallization**. Both are potentially disastrous and must be avoided. Notice that there's a tension between getting as close as possible to viability (but still having low viability and many forms of tissue disruption) and preserving ultrastructure with as much fidelity as possible, especially in such a way that it can be verified with current microscopy techniques.

* **Information-oriented cryogenic ultrastasis (AKA vitrifixation)**: a kind of **cryogenic ultrastasis** where viability is fully lost and other metrics of success are taken instead, such as microscopy and indirect evidence. In practice, the gist of "vitrifixation" is that chemical fixation protects the tissues from autolysis and putrefaction, then cryoprotective agents are gradually introduced at room temperature (for lower viscosity) until they reach high enough concentrations to subsequently provide robust vitrification at cryogenic temperatures for long-term storage. Compared to cryonics, we lose the viability metric and revival seems even more far-fetched (either very advanced nanotechnology or direct mind uploading, as most vitrifixation proponents assume), but we get zero ice crystals and tolerance to occasional temporary failure. Since cryoprotectant concentrations are so high, the fluid is essentially unfreezable (it just vitrifies), so there's no risk of recrystallization. Compared to solid room-temperature preservation, the "embedding medium" can still include large amounts of water, so it's very gentle to cell membranes and other delicate structures, and it can be easily introduced, hardened, melted and removed at safely low temperatures.

* **Aldehyde-Stabilized Cryopreservation (ASC)**: a particular **vitrifixation** protocol developed by [McIntyre and Fahy](https://www.ncbi.nlm.nih.gov/pubmed/26408851). It consists of blood washout followed by perfusion fixation with glutaraldehyde, then perfusion with 65% w/v ethylene glycol as a cryoprotectant, and then vitrified storage at -135ºC. The fixation solution also includes some additives, like [SDS](https://en.wikipedia.org/wiki/Sodium_dodecyl_sulfate) to prevent tissue shrinkage and [sodium azide](https://en.wikipedia.org/wiki/Sodium_azide) to reduce mitochondrial swelling.

* **Refrigerated ultrastasis (AKA "refrigerated liquid storage")**: a kind of **ultrastasis** where refrigeration temperatures (1-4ºC) are used for long-term storage. It's assumed that subzero temperatures are not option (to avoid ice formation). Since this procedure must involve some form of fixation, occasional short periods at room temperature are generally acceptable.

* **Room temperature ultrastasis (AKA "chemopreservation")**: a kind of **ultrastasis** where the specimen is stored at room temperature, without any form of active cooling. Durable, zero-maintenance, passive measures to avoid temperature peaks in hot regions, such as insulation and heat sinks would be acceptable.

* **Liquid ultrastasis (AKA "room temperature liquid storage", "liquid chemopreservation")**: preservation at room temperature in a liquid bath. Its relevance is mainly historical, but it might be worth considering if the liquid is other than water (because of concerns about long-term, non-enzimatic proteolysis) and it's particularly viscous, like for instance glycerol.

* **Solid ultrastasis (AKA "solid chemopreservation")**: a kind of **room temperature ultrastasis** where the specimen is preserved in a fully solid state, thereby ensuring negligible diffusion damage during long-term storage.


The main emphasis of this wiki will be on **solid chemopreservation (solid ultrastasis)**, because it best fits the goal of affordable, zero-maintainance long-term storage while minimizing the risk of gradual information-destroying chemical damage.


## Advantages and drawbacks of solid chemopreservation compared to cryonics and vitrifixation

If a **solid ultrastasis** technique was developed that could serve as a drop-in replacement for cryonics (one which is applicable with acceptable quality in every situation where cryonics is an option), brain preservation would probably become a dramatically more affordable, reliable, convenient and popular practice. Room-temperature storage removes the need for:

* long-term maintainance
* special storage facilities
* the continued existence of organizations responsible for those tasks

In theory, solid ultrastasis would allow cheap and robust storage options like storage in remote warehouses with only security camera vigilance, if any. Temperature stability can be provided through simple, passive means like insulation and thermal inertia. Another option, if the legal framework makes it possible, would be for families to keep the preserved brains of their loved ones, much like some currently keep their ashes. This would make the long-term storage cost essentially zero without having to rely on massive economies of scale. This is an important detail, because cryonics could indeed be made reasonably affordable if it became popular enough, but not so much as things are.

Of course, developing such a chemopreservation procedure is easier said than done, and that's the main problem.

Some discussion of the advantages, drawbacks and relevant issues:

* [In Praise of Cold](https://www.biostasis.com/in-praise-of-cold/)
* [Chemopreservation: The Good, the Bad and the Ugly](https://alcor.org/Library/html/chemopreservation.html)
* [Q: Why not chemical fixation instead of cryopreservation? [from the Alcor FAQ]](https://alcor.org/FAQs/faq02.html#cryopreservation)
* [Alcor Position Statement on Brain Preservation Foundation Prize](https://www.alcor.org/blog/alcor-position-statement-on-brain-preservation-foundation-prize/)

Many techniques which are useful for cryopreservation are either directly applicable or easily adaptable to chemopreservation. Here's a nice summary of experimental cryopreservation strategies:

* [New Approaches to Cryopreservation of Cells, Tissues, and Organs](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6558330/)

**Vitrifixation** has the advantage, among others, of being already validated in the form of **ASC**. Under [ideal laboratory conditions](https://www.sciencedirect.com/science/article/pii/S001122401500245X?via%3Dihub), where both perfusion steps reach every region of the brain, the brain can be stored at room temperature for some time (it's not clear for how long) or even thawed and re-vitrified without substantial damage. In practice, though, some issues remain:

* Since the procedure is designed to tolerate only short periods of room temperature storage, we still need the maintainance associated with traditional cryonics.
* The ideal laboratory conditions **start with alive and healthy specimens**, where perfusion quality is optimal. In contrast, cryonics patients must be declared legally dead before the procedure can start, and in many real-world cases, for a variety of reasons, PMIs (post-mortem intervals) end up being quite long. This means that some regions of the brain may end up poorly fixed, which can be catastrophic because the procedure involves slow cryoprotectant perfusion at room temperature.
* If current ASC protocols are indeed as sensitive to impaired perfusion as feared by their proponents (hence the **BPF** insistence on antemortem application), that means neither **ASC** nor other techniques with similar limitations can work as a drop-in replacement of traditional cryonics, only as an option for those lucky cases where PMIs are short enough.

## Currently available options

At least one cryonics organization ([Oregon Cryonics](http://www.oregoncryo.com/services.html)) seems to offer a form of **vitrifixation** similar to **ASC**. Interestingly, they [also offer](http://oregoncryo.com/services.html) **"liquid storage"** at a very affordable price. The brains are stored under refrigeration, as described in their [case reports](http://www.oregoncryo.com/caseReports.html), so in this wiki's terminology that would be **refrigerated liquid storage** or **refrigerated ultrastasis**.

Unfortunately, at this point there doesn't seem to be a peer-reviewed protocol for **solid ultrastasis**, and no organization offers that service.

## Summary: feasibility, main concerns, most promising techniques

In short, there seems to be reason to believe that a viable protocol for **solid ultrastasis** can be developed in the not-too-distant future, given enough funding for reasearch and validation. Some crucial characteristics we want:

* **No need for zero or unusually short PMIs:** the acceptable PMI (post-mortem interval) should ideally be determined by the damage already present, like it is for cryonics. In any case, accepting routine anatomopathologic PMIs (a few hours at room temperature, plus several hours or a couple of days refrigerated) would greatly lower logistic complexity and therefore cost and accessibility.
* **No overly expensive, radioactive or otherwise impractical treatments:** 
* **Durability:** we should pay attention to phenomena like **recrystalization** and maybe [non-enzymatic proteolysis](https://en.wikipedia.org/wiki/Proteolysis#Non-enzymatic_proteolysis). Resistance to suboptimal conditions of temperature and humidity is also important.


### The membrane lipid conundrum: should we insist on preserving them?

Membrane lipids are a big concern regarding whole-brain embedding. Most resins of common use in electron microscopy will either require previous dehydration with organic solvents that remove those lipids, or act as organic solvents themselves. For small tissue samples there's a variety of tricks to keep lipids in place (**osmium tetroxide** postfixation, high-pressure freezing followed by freeze-substitution, use of **uranyl acetate** in the cold dehydration medium, polymerization at subzero temperatures through **UV or blue light**..) but for a whole human brain most of those tricks become either too expensive, too slow or downright impossible.

There are still a few tricks that seem to scale well, like:

* Progressive lowering of temperatures (PLT), which is to lower the temperature as the organic solvent gradually lowers the freezing point of the water-solvent mixture (see [Robertson, 1992: An appraisal of low‐temperature embedding by progressive lowering of temperature into Lowicryl HM20 for immunocytochemical studies](https://onlinelibrary.wiley.com/doi/abs/10.1111/j.1365-2818.1992.tb03253.x)).
* Use of **tannic acid (TA)** and **phosphotungstic acid (PTA)** to protect the lipids (at least they aren't expensive or very toxic)
* Use of less problematic replacements for **uranyl acetate**, like **neodymium acetate** and lantanide mixtures. They work as stains, it's unclear whether they also provide protection. Neodymium acetate can only be used in liquid water, it's not soluble in cold organic solvent.
* Cryoprotection followed by vitrification-substitution (because high-pressure freezing doesn't work for big samples, and freeze-substitution creates big, disruptive ice crystals). This one is hypothetical, we haven't found it in the literature so far.
* High-penetration radiation curing at low temperatures. This is also mostly hypothetical, because the literature found so far is not in the context of histology. The main strategies would be:
  * [X-ray curing](https://www.univ-reims.fr/gallery_files/site/1/1697/1713/12612/13561.pdf)
  * Upconversion of high-penetration NIR light to UV or blue light via [upconverting nanoparticles](https://en.wikipedia.org/wiki/Upconverting_nanoparticles) dispersed in the resin: [Stepuk, 2012: Use of NIR light and upconversion phosphors in light-curable polymers](https://www.zora.uzh.ch/id/eprint/67726/1/13_Mohn_NIRUpconversion_DentMater_2012_03.pdf)

Given those obstacles, two questions arise:
* What drawbacks prevent the widespread use in EM of inexpensive resins that do preserve lipids (and yes, they exist)?
* How important are lipids really? Can't we afford to let them wash away?

Regarding the **first question**, see the **embedding resins** section. In short, the resins that prevent the loss of lipids generally polymerize in aqueous solution to form an hydrogel, then the hydrogel must be dried, and sometimes (like in the **PAM resin**), a final treatment with a crosslinker like glutaraldehyde prevents the dried resin from taking up water and expanding again. The main reported problems seem to be mechanical properties (they can be hard to cut in the microtome, and many plasticizers can dissolve lipids, defeating the purpose) or, more concerning, in some cases there's an "intrinsic graininess" that limits EM resolution. The latter isn't reported in all, but there's some mention in the literature that it's frequent in aqueous resins. It's probably a result of polymer crystal formation. If it doesn't actually destroy cellular structures, and the resolution is enough for a connectomic-level quality evaluation with current technologies, it doesn't seem a big concern.

Regarding the **second question** ("how important are lipids?"), there are, in turn, two possible reasons to worry about the loss of lipids:

* Their importance as information-bearing biomolecules
* Their importance as structural elements and the destructive effect of their loss

As information-bearing biomolecules their importance seems limited, which is reflected in the popularity of "tissue-clearing" protocols for 3D superresolution optical microscopy that in most cases (especially for thick samples) involve delipidation (see [Ariel,2017: A beginner’s guide to tissue clearing](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5336404/) ). One reason to believe that is that they tend to move freely on the membrane surface and even change phase reversibly, which is incompatible with preserving positional information.

Current neuroscience seems to indicate that stable, long-term information in the brain is ultimately determined and controlled by the structure and interaction of proteins. For starters, the shape of the cell (including axon, dentrites, dendritic spines, etc) is mostly determined by the [cell cortex](https://en.wikipedia.org/wiki/Cell_cortex), which is an internal membrane made of proteins like **actin** and **myosin**. The cell cortex is attached to the cell membrane through [ERM proteins](https://en.wikipedia.org/wiki/ERM_protein_family), and it keeps integral membrane proteins in place through [ankyrins](https://en.wikipedia.org/wiki/Ankyrin) , which attach to those proteins and to the [spectrin](https://en.wikipedia.org/wiki/Spectrin) in the cell cortex. Beyond the level of single cells, there are multiple cell adhesion mechanisms that shape neural circuits and keep connections in place, and they are usually mediated by proteins.

We can't rule out that lipids encode some non-redundant information, for instance in the relative concentrations of various kinds of lipids, even if they are homogeneously distributed. Of course, much more complex information can be encoded when the lipids take on a more spatially ordered structure, as it happens in [lipid rafts](https://en.wikipedia.org/wiki/Lipid_raft), but these structures also involve proteins and they tend to be more robust and harder to extract with detergents and similar. For instance, see this quote from [Fivaz, 2003](https://www.cell.com/fulltext/S0896-6273(03)00634-2):

>A number of lipids with relatively long and saturated acyl chains [i.e., palmitoylation or PI(4,5)P2] have been shown to confer affinity for liquid-ordered, cholesterol-rich, **detergent-resistant membrane domains** both in vivo and in vitro (Brown and London, 2000). The size of **these membrane domains, or rafts,** has been estimated in independent studies to be in the tens to hundreds of nanometers scale (Pralle et al. 2000, Prior et al. 2003, Varma and Mayor 1998). Importantly, the size and composition of rafts can be dynamically altered by the “signaling status” of membrane-associated signaling complexes, suggesting that rafts may serve as regulated submicron platforms that spacially organize signaling pathways at the plasma membrane. Such an activity-dependent partitioning in and out of rafts has recently been observed for H-Ras at the plasma membrane and is likely to be functionally important (Prior et al., 2001).

>From a functional perspective, local concentration of a subclass of signaling proteins in lipid microdomains offers a unique mechanism to segregate signaling processes into spatially distinct (raft and non-raft) membrane domains. This differential localization of membrane-anchored signaling proteins may enable a form of signaling selectivity based on membrane partitioning at the submicron level. Importantly, transient association of signaling proteins with rafts may be sufficient to promote a specific set of protein-protein interactions required to trigger a particular signaling event.

>Although lipid rafts have now been implicated in numerous signaling pathways in nonneuronal cells (see Simons and Toomre, 2000, for a review), **much remains to be done to determine the protein/lipid composition of these domains** and, most importantly, to determine to what extent they are functionally involved in the spatial regulation of signaling pathways. Particularly in neurons, the potential roles of rafts and other microdomains in controlling the localization and timing of signaling processes have still to be addressed.


For more information:
* [Fivaz, 2003: Specific Localization and Timing in Neuronal Signal Transduction Mediated by Protein-Lipid Interactions](https://www.cell.com/fulltext/S0896-6273(03)00634-2)
* [Horton, 2003: Neuronal Polarity and Trafficking](https://www.cell.com/neuron/fulltext/S0896-6273(03)00629-9)
* [Sampo, 2003: Two Distinct Mechanisms Target Membrane Proteins to the Axonal Surface](https://www.cell.com/neuron/fulltext/S0896-6273(03)00058-8)

### What about nucleic acids?

Nucleic acids are also said to intervene in long-term memory. DNA seems to be better preserved by formaldehyde than RNA, and low temperatures (4ºC) improve RNA preservation ([Bussolati, 2011: Formalin Fixation at Low Temperature Better Preserves Nucleic Acid Integrity](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0021043)). The elimination of water (and oxygen) should lead to acceptable long-term preservation, aside from the immediate damage caused during fixation and embedding. It's worth exploring other ways to better preserve nucleic acid, but most alternative fixatives are based on alcohols and are less likely than aldehydes to preserve cellular ultrastructure.

That said, the importance of nucleic acid expression as an independent encoder of long-term memory seems limited in the sense that any effect of nucleic acids would have to manifest itself through the synthesis of proteins, which takes some time (at least a few minutes; see [Ben-Ari, 2010: The life of an mRNA in space and time](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2864715/) and, less formally, [this UMass lecture](http://people.umass.edu/bioch623/623/Second.Section)). It seems unlikely that nucleic acids can directly intervene in information processing by synthesizing proteins in real time, so the behavior of a human brain in a time frame of seconds to minutes should be characterizable without knowledge of long-term memory encoded in DNA methylation states or similar. The latter would only play an accessory role in long-term consolidation of memory. In other words, a loss of nucleic acid information can't result in any additional amnesia or personality alteration which is experienced and detectable immediately after revival, only in failure to remember things that would otherwise "come back" after a while, or in different choices or subtle personality changes that would arguably be harmless in terms of mental continuity.

For more information:
* [Gouveia, 2016: Nucleic Acids Extraction from Formalin-Fixed and Paraffin-Embedded Tissues](https://www.intechopen.com/books/nucleic-acids-from-basic-aspects-to-laboratory-tools/nucleic-acids-extraction-from-formalin-fixed-and-paraffin-embedded-tissues)
* [Miething, 2006: Effect of Fixation to the Degradation of Nuclear and Mitochondrial DNA in Different Tissues](https://journals.sagepub.com/doi/full/10.1369/jhc.5B6726.2005)
* [Falconi, 2007: Effect of Fixative on Chromatin Structure and DNA Detection](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.652.6299&rep=rep1&type=pdf)


### The extracellular space and the extracellular matrix

These are two separate concepts which are sometimes mentioned in relation to the efficacy of fixatives to preserve ultrastructural details, especially of brain tissue.

#### The extracellular space

This term simply refers to the "empty" (devoid of relevant structures) space between neurons. Under certain conditions, fixation makes neurons swell and get closer to each other, so it is said that the **extracellular space** is partly lost. Swelling doesn't change the brain topology or erase information. In fact, in some cases it's reversible. The main reason why it's a concern seems to be that automated recognition of synapses works much better when neurons are clearly separated, so it's desirable to "preserve the extracellular space", usually by osmotic procedures like adding sucrose to the fixation medium or simply increasing the osmolarity of the fixation buffer ([Pallotto, 2015](https://elifesciences.org/articles/08206)). In some studies, the reasoning is taken to its logical conclusion, going beyond the preservation of the natural extracellular space and actually causing some dehydration and shrinking of neurons so that synapses become even more easily detectable.

For more information:
* [Pallotto, 2015: Extracellular space preservation aids the connectomic analysis of neural circuits](https://elifesciences.org/articles/08206)

#### The extracellular matrix
The [extracellular matrix](https://en.wikipedia.org/wiki/Extracellular_matrix)  the extracellular matrix (ECM) is a three-dimensional network of extracellular macromolecules, such as collagen, enzymes, and glycoproteins, that provide structural and biochemical support to surrounding cells. Its main components are proteins like collagen and elastin, proteoglycans, non-proteoglycan polysaccharides like hyaluronic acid (AKA hyaluronan).

According to some studies, aldehydes are good for fixing proteins and related biomolecules but not so efficient at fixating hyaluronic acid. For instance, see this quote from [De la Motte, 2011](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3201155/):

>As mentioned above, cell cultures and excised tissue may be preserved in either alcohol-based or aldehyde-based fixatives and successfully used for hyaluronan detection. However, the patterns of staining are specific to the fixative, so direct comparisons between tissues fixed under different conditions are not possible (Lin et al. 1997). Evanko et al. (2009) have recently tested and compared the common in vitro fixation methods used in HA studies. Unlike the other glycosaminoglycans that have covalently linked protein components, HA is not necessarily strongly integrated into the matrix, and washout during processing is possible. Cetylpyridinium chloride (CPC) precipitation of HA in tissue results in superior retention in loose connective tissue (Ripellino et al. 1985; Lütjen-Drecoll et al. 1990; Nishikawa et al. 1996). In relatively dense matrix where HA is heavily linked with other proteins such as CD44, aggrecan, and versican, CPC is not generally used. In addition, CPC is autofluorescent and therefore would interfere with specific fluorescent detection methods.

>Our lab methods rely primarily on alcohol-based fixation procedures, with excellent results predominating. Recently, Evanko et al. (2009) have demonstrated in comparison assays that acid-formalin-ethanol fixative (3.7% formaldehyde-PBS, 70% ethanol, and 5% glacial acetic acid, all v/v) described previously (Lin et al. 1997) is superior in preserving the very fine HA matrix structures and resulted in less HA washout than formalin fixation. For cells grown in monolayer culture, cold (−20C) 100% methanol fixation for 10 min followed by air-drying generally works well for preserving the lengthy HA cable structures. Using alcohol fixatives as opposed to aldehydes has the added benefit that antigen retrieval—sometimes required because aldehydes can crosslink proteins and change the antigenic structure—can be avoided when antibody co-staining in the same preparation.

>For colon tissue preservation of HA, we obtain excellent results by fixation with Histochoice, a product that contains a low concentration of the aldehyde, glyoxal. Freshly dissected tissue submerged in Histochoice (>10 volumes Histochoice/1 volume of wet tissue sample) may remain for 1 and 7 days at room temperature before processing and paraffin embedding. However, Histochoice may not be optimal for preservation of HA in all tissues, and most investigators recommend directly comparing fixatives for specific tissues and species initially before conducting large experiments. Formalin fixed or fresh-frozen tissues also successfully stain for HA. In our application, formalin fixation results in higher background autofluorescence that interferes with our confocal fluorescence microscopy results, whereas the fresh-frozen method compromises tissue morphology. The choice of preservation method can also be dependent on which antibodies are being used for co-detection of molecules in addition to HA.


The addition of tannic acid to fixation media has been proposed to improve the preservation of hyaluronic acid and other extracellular matrix components, for instance see this quote from [Singley, 1980](https://link.springer.com/article/10.1007/BF00493158):

>This study describes a method, which makes use of tannic acid (2%) as a component of a paraformaldehyde-glutaraldehyde based fixative, to reveal the presence and ultrastructure of glycosaminoglycans in the extracellular matrix. The ultrastructure of the extracellular matrix in the stage 24 chick embryo wing is examined after fixation by several procedures. After fixation in the absence of tannic acid, the intercellular spaces contain little extracellular matrix, except for occasional fibrils (collagen?). On the other hand, when tannic acid is included in the primary fixative, the intercellular spaces contain considerable amounts extracellular matrix which includes 3±0.5 nm filaments, ±30 nm granules, as well as putative collagen fibrils. The 3±0.5 nm diameter fibrils are not observed when the limbs had been injected in ovo with Streptomyces hyaluronidase (specific for hyaluronic acid) prior to fixation. Furthermore, the 3±0.5 nm fibrils resemble authentic hyaluronic acid that had been fixed by the same procedure in the presence of tannic acid. Limbs treated with tannic acid after osmication contained only small amounts of extracellular material, which was confined largely to cell surfaces. These results demonstrate that the use of tannic acid in the primary fixative can serve as a useful method for the ultrastructural visualization of several extracellular matrix materials, including hyaluronic acid.

The importance of an improved preservation of the extracellular matrix (over that provided by standard fixation protocols) is unclear. Some studies have pointed to the **possibility that long-term memory is encoded in holes in the PNN** (perineural network, a form of extracellular matrix)  (see [Tsien, 2013](https://www.pnas.org/content/110/30/12456)). Their role would be in restricting and selectively allowing synaptic connections, providing a redundant form of storage rather than a primary one. For instance, see this quote from [Tsien, 2013](https://www.pnas.org/content/110/30/12456):

>New techniques will need to be developed to test the hypothesis that very long-term memories are stored in the pattern and size of holes in the PNN and that the holes are dynamically created or enlarged by the above-listed enzymes. In this view, the PNN is like a punched card, fantastically convoluted in 3D, in which the position and size of holes **preserve the long-term location and strength of synapses** (Fig. S1 and Movie S1).


It seems well established that immediately available long-term memory is encoded in synaptic connections and weights, the latter being influenced by synaptic contact surface, proximity, membrane channel density and concentrations of certain cytosol and membrane proteins.

For more information:
* [De la Motte, 2011: Viewing Hyaluronan](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3201155/)
* [Singley, 1980: The use of tannic acid for the ultrastructural visualization of hyaluronic acid](https://link.springer.com/article/10.1007/BF00493158)
* [Tsien, 2013: Very long-term memories may be stored in the pattern of holes in the perineuronal net](https://www.pnas.org/content/110/30/12456)

### Chosen candidate preservation techniques, so far

A suitable preservation protocol will usually have the following steps:

* Fixation
* Hydrogel-based protection
* Infiltration
* Solidification (drying or curing)
* Coating (mainly for humidity-sensitive embeddings. It's also possible to simply rely on packaging)
* Packaging (it should be mechanically robust, airtight, opaque and thermally insulating)

What follows is a brief description of each step and the best candidate techniques found so far to accomplish it. More details and other techniques can be found in the section [Relevant research topics](https://github.com/ultrastructural-preservation/chemopreservation/wiki#relevant-research-topics).

### Fixation

We should start with a fast **primary fixation** which is not too detrimental for [IHC](https://en.wikipedia.org/wiki/Immunohistochemistry) purposes, which means we should only use moderate amounts of glutharaldehyde and larger amounts of formaldehyde and/or glyoxal. Then we may want to secure the ultrastructure with the SHIELD treatment, a IHC-friendly, epoxide [protective hydrogel](https://github.com/ultrastructural-preservation/chemopreservation/wiki#hydrogel-based-protection).

**Perfusion fixation** is the fastest and simplest method when for intact circulatory systems, and it's worth exploring in conjunction with other techniques even when perfusion is suboptimal. That said, given the fact that perfusion fixation is not always possible or sufficient and simple immersion fixation is notoriously slow, it's crucial to have other options to accelerate fixation without depending on the vasculature. Some promising ones are **convection-enhanced delivery** and **ultrasound-accelarated fixation**, since they can make the process several times faster (compared to simple immersion fixation) with little or no disruption of tissues (compared to slicing) and under normal environmental conditions (compared to high-pressure techniques). They can be combined.

It's worth finding out more about **hyperbaric fixation**, since it seems really fast and noninvasive, but only one reference was found to it, it's about preservation of fish for a museum and it's more focused on practical aspects than scientific basis or evidence of effectiveness.

It remains to be seen whether **noninvasive assessment** of fixation quality (through [CT](https://radiopaedia.org/articles/ct-perfusion-in-ischaemic-stroke), MRI (see [Dawe, 2009: Postmortem MRI of Human Brain Hemispheres: T2 Relaxation Times during Formaldehyde Fixation](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2713761/)), echography, **acoustic interferometry** (see [Bauer, 2016: Active monitoring of formaldehyde diffusion into histological tissues with digital acoustic interferometry](https://www.spiedigitallibrary.org/journals/Journal-of-Medical-Imaging/volume-3/issue-01/017002/Active-monitoring-of-formaldehyde-diffusion-into-histological-tissues-with-digital/10.1117/1.JMI.3.1.017002.full?SSO=1)) or similar) will be needed, or a reliable **"blind" protocol** can be developed and validated, with the subsequent reduction in complexity and cost.

### Hydrogel-based protection

This step can be optional, depending on the kind of procedure, but it's very versatile, compatible with most kinds of subsequent treatments, so it's generally recommended. It stabilizes proteins against denaturing, which is good for IHC, and it preserves the shape of membranes and organelles (good for ultrastructure) while attaching to membrane proteins (again, good for IHC). Being an hydrogel, the tissues remain accessible to water and other solvents for further treatment.

It may well be a workable option to simply air dry this hydrogel-based protection without any further embedding. In that case, we can say that the hydrogel-based protection step is omitted and the protective hydrogel is the resin for infiltration and solidification (see below).

For more information see the [protective hydrogel](https://github.com/ultrastructural-preservation/chemopreservation/wiki#protective-hydrogel) section.

### Infiltration

We can evaluate and compare embedding media according to a number of criteria, like low viscosity, stability (not polymerizing too fast), lipid preservation, obtainable EM image quality, etc. An important aspect is the ability to penetrate cell membranes with little disruption of lipids. This is easier for small monomers than for bigger pre-polymerized molecules, but even in the latter case, there's reason for optimism. See, for instance, this quote from [Tokuyasu, 1988: Use of poly(vinylpyrrolidone) and poly(vinyl alcohol) for cryoultramicrotomy](https://link.springer.com/article/10.1007%2FBF01007491):

> If the penetration of PVP into the cell interior is deemed to be necessary, for example, in the case of highly hydrated tissues such as
very early embryos, then, one may treat fixed cells or tissues lightly with non-ionic detergent to make the plasma and other membranes permeable to PVP. In our experience, such treatment does not cause serious structural damage to the specimens. 


We mainly contemplate these options:

* **A solid, water-soluble, extractable medium** like [PEG](https://github.com/ultrastructural-preservation/chemopreservation/wiki#peg-polyethylene-glycol-aka-carbowax-macrogol-embedding), or maybe a [sugar mixture](https://github.com/ultrastructural-preservation/chemopreservation/wiki#sugar-mixture-embedding). Non-cross-linked aqueous resins like [PVA](https://github.com/ultrastructural-preservation/chemopreservation/wiki/PVA) are also extractable with hot water or **DMSO**, but the process is slow and some loss of structure may result. Cell membranes may need to be permeabilized with a soft detergent treatment as mentioned in [Tokuyasu, 1988](https://link.springer.com/article/10.1007%2FBF01007491). It may be a good idea to use [hydrogel-based protection](https://github.com/ultrastructural-preservation/chemopreservation/wiki#hydrogel-based-protection) in advance, to avert any structural damage caused by partial loss of lipids, but this may preclude **expansion microscopy** of biopsies. This kind of embedding would preserve quite well the lipids, IHC properties and 3D accessibility of tissues. So it would **maximize immediate preservation quality feedback.**, which researchers would probably appreciate, given that, unlike it's the case for cryonics, biological viability metrics are not an option. It would also be **quite inexpensive and straightforward**. The downside is some concerns about robustness and durability, since the embedding medium is hygroscopic and partially water-soluble, so it needs **protection against moisture**, either through adequate **packaging** or some **coating** or both.

* **A [protective hydrogel](https://github.com/ultrastructural-preservation/chemopreservation/wiki#hydrogel-based-protection) for subsequent air drying at room temperature**. This option would be simple and inexpensive and presumably good on lipids and ultrastructure. No studies have been found so far that correspond exactly with procedure, but **PAM resin** embedding is very similar, the main difference being a final glutaraldehyde bath to cross-link the dried polymer, preventing subsequent expansion in water. The specimen would have to be **protected from moisture**, like it's the case with the extractable medium. It provides 3D access for IHC and superresolution microscopy but, unlike pure extractable medium embedding, it's probably incompatible with expansion microscopy, unless a hydrogel specfic of expansion microscopy is used as protective hydrogel.

* **A tested [resin](https://github.com/ultrastructural-preservation/chemopreservation/wiki#resin-embedding) with low lipid extraction**, like the water-soluble epoxy Durcupan, or the aqueous resins GACH, PAM or PVA. The last one (PVA) is also mentioned as a possible extractable medium, but it's not very good in that aspect. It would be possible to have a separate **hydrogel protection** step and then infiltrate with aqueous resin, but that may be a bit redundant and the infiltration time would probably be rather long. These resins are also friendly to IHC, but only the surface is available, so microscopic analysis of biopsies will require extensive slicing.  This option is simple, inexpensive and quite durable and robust. **It may well be the best option overall.** The downside, compared to **extractable embedding**, is that we only have surface access for biopsy staining, not 3D acess. Compared to acrylic resin embedding, the downside is that for a large organ like the brain it can take a long time to fully dry, and there's always more water trapped in the polymer because we didn't infiltrate with a pure, solvent-free monomer at any point.

* **A low-viscosity resin with good IHC characteristics, taking measures to reduce the loss of lipids and minimize its impact on ultrastructure**. A good option regarding IHC is an acrylic [resin](https://github.com/ultrastructural-preservation/chemopreservation/wiki#resin-embedding) like [GMA](https://www.emsdiasum.com/microscopy/products/embedding/technovit.aspx), [LR White](https://www.emsdiasum.com/microscopy/technical/datasheet/14380_LR_white.aspx) or [Lowicryl K11M](https://www.emsdiasum.com/microscopy/technical/datasheet/14330b.aspx). To reduce lipid loss and its impact on ultrastructure, this should be done after a good hydrogel-based protection, then aqueous tannic acid, and then partial (ca 70%) dehydration with ethanol, to which phosphotungstic acid (PTA) is added. This option provides a robust and durable embedding with good ultrastructure preservation which is readily observable through both EM and superresolution optical microscopy. The downsides is a somewhat higher cost, the slow diffusion of TA and PTA (unless we don't mind losing much of the lipids because their shape is preserved), some loss of immunorreactivity and, of course, only surface rather than 3D access for staining.

Hydrophobic resins are very popular for electron microscopy and they have great durability but they require **full dehydration**, which is bad for lipids and protein immunoreactivity (bad for IHC), and their hydrophobic surfaces present additional problems for IHC. If we did decide to use them, it would have to be a resin with low viscosity at low temperatures, like **Lowicryl HM20** or **Lowicryl HM23**. We would use hydrogel protection, then tannic acid bath, then low-temperature dehydration with ethanol or THF (better than acetone for radical polymerization because acetone is a scavenger of free radicals), to which phosphotungstic acid (PTA) is added. We would probably have to use something like [convection-enhanced delivery (CED)](https://github.com/ultrastructural-preservation/chemopreservation/wiki#convection-enhanced-delivery) to accelerate this protective staining. Then, after full infiltration, we would raise the temperature but not much higher than 40 ºC, at least for the initial polymerization, as we do for acrylic resins (see **Solidification** below).

That said, there are examples in the literature of nonpolar, hydrophobic resins used for whole-brain embedding of cleared mouse brains with good results (see [Nie,2020](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7001627/) for the use of **DER-332** and [Gang, 2017](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5349086/) for the use of **Lowicryl HM20**). Even more relevantly, there's also explicit reference to the use of **Lowicryl HM20** for immunoelectron microscopy (see [Anderson, 1991: A rapid method for the preparation of yeast for immunoelectron microscopy using Lowicryl HM-20](https://pubmed.ncbi.nlm.nih.gov/1886000/)).


### Solidification

Aqueous embeddings are usually air dried at room temperature. In order to further minimize protein denaturation, the first stage of drying, where much water is still present, can be done in a dessicator at 4ºC or so. Vaccuum can also accelerate drying without raising the temperature. There's mention in the literature of room temperature air drying of a cat brain (using [PVA](https://github.com/ultrastructural-preservation/chemopreservation/wiki/PVA)), which is quite large.

Acrylic resins are cured at 40-60 ºC. We should try to keep the temperature as low as possible, especially to preserve immunoreactivity but also ultrastructure. Also, if the temperature gets too high, it can lead to runaway polymerization, which is very exothermic. An option is to start at around 40ºC and gradually increase it as the resin hardens. Vacuum is mentioned in the literature as a way to lower curing temperatures, and in this case it's well worth it. For small samples, it's common to polymerize at very low temperatures (from -15ºC for LR WHITE, down to -80ºC for some Lowicryls) via UV or blue light, but there's no easy way to do that with a large organ. Possible options to explore are upconverting nanoparticles that transfrom NIR (near infrared, more penetrating than visible light) into blue light, or X-ray curing, but we haven't found literature about their use in microscopy, so heat curing should be good enough, and if it isn't, then acrylic resins should be avoided altogether for now, given that other good options are available.


### Coating

For long-term storage, if the embedding isn't robust enough, it may be advisable to cover the specimen with a protective [coat](https://en.wikipedia.org/wiki/Coating) to keep moisture and air away. Even a resin that can't be used for embedding may be adequate for this purpose. For instance, a lacquer can be added progressively, in thin layers, so that the solvent evaporates before it can alter the embedding. The coating should never get too close to the brain tissue itself, instead there should be 5-10 mm or more of embedding resin around the latter. It's important to gather at least indirect information on the long-term effects of this heterogeneous structure before adopting it in a protocol. A possible problem is that different expansion rates might lead to cracks.

### Packaging

Packaging should at least protect the brain mechanically, against light and air (especially oxygen and moisture). The innermost layer should be **transparent** and **airtight**. It may include small bags of protective chemicals, like a dessicant against moisture and iron filings against oxidation. Visual chemical indicators for quick evaluation may also be advisable. It should be housed in an openable case that provides mechanical protection and insulation against light, temporary high temperatures (including several hours a day well above 40ºC) and fire. For at least the first few months, maybe years, the brain should be subject to periodic visual inspection and other mild forms of maintenance. If many brains are stored together, costly or bulky forms of protection can be provided collectively rather than individually.

### Graphical summary

![protocols-graphviz-v2](https://user-images.githubusercontent.com/54045250/171432271-7708ba8d-adf2-41a7-b71c-0eb929914d0f.png)

# Relevant research topics

## Fixatives

It's important to distinguish **primary fixation**, which only aims to stop the autolytic destruction of tissues by binding and denaturing the relevant enzymes, from **secondary fixation**, which aims to protect the tissues for long-term storage or further processing. Both kinds of fixation can be combined in one, but that doesn't have to be the case.

Formaldehyde is usually preferred for large organs in anatomopathology because of its high diffusion rate, but some sources point out that the actual fixation rate is much lower, and it's said to introduce more fixation artifacts than glutharaldehyde.

Glutaraldehyde is usually favored for EM, because it leads to better ultrastructure, but its diffusion rate is much lower, although it does fix tissues faster than formaldehyde once it reaches them. An advantage of glutharaldehyde is that, unlike formaldehyde, it's not very volatile and it's not classified as a known carcinogen.

For IHC, formaldehyde is said to be better than glutharaldehyde because it leads to less protein denaturation, and also because glutharaldehyde-fixed tissues tend to develop spontaneous fluorescence which can interfere with the observation of fluorescent stains.

Glyoxal is reported ([Richter, 2018: Glyoxal as an alternative fixative to formaldehyde in immunostaining and super-resolution microscopy](https://pubmed.ncbi.nlm.nih.gov/29146773/)) to combine the advantages of the two other aldehydes (fast to diffuse and to act, good for IHC and ultrastructure, not a known carcinogen, not quite as volatile as formaldehyde). The main problem is the lack of validation, that is, it's not used very frequently.

It's frequent to combine two or more fixatives in a fixative solution for best results.

## Perfusion fixation

By far, the simplest and fastest fixation method, as long as circulation isn't impaired by blood clots or other phenomena. In practice, it seems to give good results for anatomopathologic purposes, but given its dependence on the circulatory system it seems sensible to look into backup strategies. Extracting the brain from the skull (ex situ fixation) seems to give better results than leaving it inside (in situ fixation), especially in cases where blood flood is impaired by edema caused by strokes or other causes. This condition is sometimes called RICT (raised intracranial tension) or “pump brain". On the other hand, ex situ fixation increases the risk of mechanical damage to the brain, so more careful handling is required. A mentioned compromise is to open holes in the brain to release pressure. We should further explore the possibility of removing the upper part of the skull and replacing it with a transparent perforated barrier, either rigid or rubbery, so that the brain can expland freely and it's visible and accessible and readily soaked in fixation fluid without having to remove it. Of course, as mentioned in McFadden-2019, fixation of the whole head is less compatible with an open-coffin funeral than simply extracting the brain.

Some sources:

* [Sharma, 2006: Rapid fixation of brains: a viable alternative?](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC1860363/)
* [Adickes, 1997: Use of perfusion fixation for improved neuropathologic examination](https://pubmed.ncbi.nlm.nih.gov/9372749/)
* [McFadden, 2019: Perfusion fixation in brain banking: a systematic review](https://pubmed.ncbi.nlm.nih.gov/31488214/)


In the context of cryonics it's well known that, even though neurons can withstand relatively long periods of ischemia, in practice every minute counts because perfusion becomes increasingly difficult:

* Blood clots accumulate
* Blood vessels collapse and become closed because of several factors, such as inflammation of the endothelium and external pressure caused by tissue edema
* The blood-brain barrier breaks and then perfusion can flood and disrupt the brain parenchyma.

The mildest forms of impaired perfusion can be treated with medication according to clinical practice for stroke patients. The relevant concepts are [reocclusion, no-reflow and hemorragic transformation](https://www.mdpi.com/1422-0067/18/12/2669/htm). The effectiveness of those treatments is limited, though, and at some point capillaries and even larger blood vessels are simply too deteriorated to respond to medication.

Still, studies show that in some cases it's possible to fully restore brain circulation [up to four hours post-mortem](https://www.nature.com/articles/s41586-019-1099-1). This is especially relevant in that it suggests that perfusion fixation of good quality can be achieved after legal death, as is the usual practice in cryonics, without the need to seek a new legal framework where terminally ill patients undergo the procedure while still legally alive.

Cryonics procedures often perform minimal perfusion or ommit perfusion altogether when the [PMI (post-mortem interval)](https://en.wikipedia.org/wiki/Post-mortem_interval) is too long, going for a straight freeze instead. This is not an option for a chemopreservation protocol that involves storage at room temperature.

When perfusion becomes impossible or dangerous, the only commonly used alternative seems to be [immersion fixation](https://github.com/ultrastructural-preservation/chemopreservation/wiki#immersion-fixation), which may or may not be enough (there are some encouraging results, but they are partially contradicted by other studies, so more data are needed).

Repairing the finest capillaries is way beyond current technology, but the idea is to restore access down to a certain blood vessel caliber, so that effective tissue thickness is no larger than a few millimeters. That would be enough to ensure tissues are fixed before autolysis becomes a big concern.

This restored access wouldn't provide circulation, because access to fine capillaries wouldn't be attempted. Instead, the perfusion fluid (eg a fixative solution) would either diffuse while staying at a given possitive pressure, or be subject to alternating flow, thereby entering and leaving the same blood vessels periodically.

It could be a similar procedure to [catheter-directed thrombolysis](https://www.radiologyinfo.org/en/info.cfm?pg=thrombo) but one that, besides removing blood clots, also opens up and reinforces not-too-small blood vessels via stents or some other means. It may also be desirable to increase their permeability, so that fixatives reach the brain parenchyma all along the blood vessel rather than only at the distal extremes. A laser could dig microscopic holes all allong, and then maybe [a thin semi-permeable polymer layer](https://en.wikipedia.org/wiki/Thin-film_composite_membrane#Structure_and_materials) can be added to perform a similar function as the blood-brain barrier, that is, to keep mannitol and other larger molecules inside the blood vessel while water is osmotically removed from the parenchyma. Then the fixative would penetrate quite easily due to its small size, or maybe the semi-permeable layer can be removed when edema is sufficiently reverted and mannitol is removed.

## Immersion fixation

Immersion fixation of the human brain seems to be a standard practice, and neuronal ultrastructure seems to be preserved quite well, although probably not as well as with perfusion fixation. We have to figure out whether the fixation quality is enough. This is one of the key questions to answer in order to assess the viability of delayed post-mortem chemopreservation, because once the brain is fixed there's comparatively plenty of time for further treatments.

The fixation temperature should be as low as possible without forming ice crystals, because the ralentization of autolysis more than compensates for that of diffusion. A typical temperature range is 1-4ºC. Total fixation can take up to 5 weeks, typically 2 weeks. When formaldehyde is used, it's usually 10% formalin in PBS, but sometimes 20% is used. Lower concentrations are used in animal experiments.

While glutaraldehyde can be used alone for perfusion fixation, its penetration rate is too low for immersion fixation. The usual choice is formaldehyde. It's also possible to combine the two, or [or maybe use glyoxal](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5753035/) instead, which seems to combine a penetration speed comparable to that of formaldehyde with the fixation quality comparable to that of glutaraldehyde, and with a relatively low toxicity.

### Evidence for the adequacy of immersion fixation

* [2018-02-20-Shatil-et-al](https://www.frontiersin.org/articles/10.3389/fmed.2018.00031/full): two human adult brains were stored in 10% formalin solution at room temperature for 1032 hours, doing CT scans at regular intervals and eventually inspecting them through optical microscopy. Neurons seemed to be fine, with myelin intact (see the section "Histological Validation of WM Integrity"). Sure, the resolution is not enough to evaluate the state of synapses, so we need more detailed studies.

* [2014-04-11-Liu-Schumann](https://actaneurocomms.biomedcentral.com/articles/10.1186/2051-5960-2-42): three right brain hemispheres from human adults were stored in 10% formalin at 4ºC for three years. Then samples were taken and stored in formalin for another 10 years. Some samples were also flash frozen. Preservation seems to be very good, and there are electron microscopy images available.

### Evidence against the adequacy of immersion fixation

* > "Last year we decided to broaden our investigations to delayed chemical fixation and we have not been pleased at what we have observed so far. After 1.5 years of room temperature storage the delayed aldehyde fixed brains are falling apart and continue to decompose. In small animals one might imagine that such perfusion impairment could be overcome by immersing the brains in the fixative instead but human brains are simply too large. By the time that the fixative would have reached the core of the brain, extensive autolysis will have occurred." Source: [In Praise of Cold](https://www.biostasis.com/in-praise-of-cold/)


## Vapor fixation
This treatment would be useful right after freeze-drying or a similar procedure that renders an unfixed, porous tissue. Formaldehyde would be the logical choice because of its volatility, but glutaraldehyde [has also been tested successfully](https://www.hindawi.com/journals/ijbm/2017/8947823/). Glyoxal would presumably work too. After this gaseous fixation step, it might be desirable to add a postfixation step for lipids, which would be also straightforward since osmium tetroxide is also volatile. This postfixation agent can't be used together with the aldehydes in the same step, because they react with each other. Vapor fixation with aldehydes and osmium tetroxide is [well documented](https://www.ncbi.nlm.nih.gov/pubmed/6373915).

## Formaldehyde hyperbaric fixation
Very little corroboration is available about this technique, just one source describing a protocol and a device for fixation of fish specimens for a museum. It's worth exploring because the alleged increase in fixation speed is very drastic, processing in two days what would normally take a month or so via immersion fixation.

* [Clique, 2007: Formaldehyde hyperbaric fixation](https://www.researchgate.net/publication/44735811_Formaldehyde_hyperbaric_fixation)



## Postfixation and heavy metal staining for electron microscopy

One may naively believe that staining for electron microscopy is only relevant as a treatment applied to biopsies and not en bloc to the whole brain. In practice, though, these "stains" play a fundamental role in the protection of lipids against the aggressive dehydration in organic solvent that the resins used in EM typically require. Furthermore, the loss of lipids in certain conditions can lead to the collapse and destruction of delicate cellular structures and maybe even the loss of some proteins that were fixed with aldehydes. On the other hand, these postfixatives and stains tend to be expensive and very toxic (some even radioactive) and they can interfere with optical microscopy by making tissues much darker. The main chemicals in this category are:

* **Osmium tetroxide (OsO4):** it's the only chemical that reacts with the double bonds of unsaturated membrane phospholipids and makes them insoluble. It's not compatible with IHC, so in those cases UAc is used as a protective agent instead. It's very volatile, insidiously toxic and prohibitively expensive to use in large amounts.
* **Uranyl acetate (UAc):** as a stain, it's applied after **OsO4**, often in combination with lead citrate and other heavy metal salts. As a protective agent, it's dissolved in the dehydration medium at very low temperatures, usually for freeze-substitution. It's toxic and radioactive, so many candidate replacements have been developed. They tend to work well as stains, but the protective function is way harder to mimic.
* **Lead citrate:** a heavy metal stain, almost harmless in comparison to the others.


We should avoid the use of **osmium tetroxide** (very expensive, extremely toxic and volatile) and **uranyl acetate** (toxic, radioactive). Other, moderately toxic heavy metal stains like **lead citrate** might be acceptable, but their usefulness is limited without OsO4 and UAc, and there's no real need to use them.

Inexpensive, low toxicity replacements exist, namely, for instance for LR White acrylic resin embedding, a combination of **tannic acid(TA)** as a mordant and **phosphotungstic acid (PTA)** in the dehydration medium, typically ethanol (See [Sakai, 2005](https://pubmed.ncbi.nlm.nih.gov/16505580/)). The problem is that both are slow to diffuse in the tissues, being usually limited to specimens of less than 1cm (see [Chen, 2018](https://bmcmedimaging.biomedcentral.com/articles/10.1186/s12880-018-0280-6)).

Some other low toxicity heavy metal stains to replace UAc are **neodymium acetate** and several **lantanide salts**, but it's unclear whether they help preserve cell membranes or they are only stains in the strict sense.

Using a **protective hydrogel** can simply make the loss of lipids acceptable because their shape is retained and the rest of biomolecules are adequately supported, as it's done in clearing protocols for optical microscopy. Using a water-soluble, lipid-retaining medium is also an option, at the cost of obtaining a less robust polymer than would be obtainable with a nearly pure (free of water and other solvents) monomer.

More information:
* [Sakai, 2005: Addition of phosphotungstic acid to ethanol for dehydration improves both the ultrastructure and antigenicity of pituitary tissue embedded in LR White acrylic resin](https://pubmed.ncbi.nlm.nih.gov/16505580/)
* [Chen, 2018: High-definition neural visualization of rodent brain using micro-CT scanning and non-local-means processing](https://bmcmedimaging.biomedcentral.com/articles/10.1186/s12880-018-0280-6)
* [Kuipers, 2020: Neodymium as an alternative contrast for uranium in electron microscopy](https://doi.org/10.1007/s00418-020-01846-0)
* [Hosogi, 2015: Evaluation of lanthanide salts as alternative stains to uranyl acetate](https://pubmed.ncbi.nlm.nih.gov/26374081/)
* [Nakakoshi, 2011: New versatile staining reagents for biological transmission electron microscopy that substitute for uranyl acetate](https://pubmed.ncbi.nlm.nih.gov/22146677/)
* [Novikov, 2019: A rapid method of whole cell sample preparation for scanning electron microscopy using neodymium chloride](https://www.sciencedirect.com/science/article/abs/pii/S0968432818303111)
* [Moscardini, 2020: Uranium-free X solution: a new generation contrast agent for biological samples ultrastructure](https://www.nature.com/articles/s41598-020-68405-4)


## Freeze drying
Freeze drying can be considered in two ways:

* As a fast "fixation" method when chemical fixation is too slow
* As a way to remove water at very low temperatures and without organic solvents, with optimal membrane lipid preservation

In the first case, no cryoprotectives or other chemicals are added to the tissues (that's precisely the point). Freezing is comparatively quick. The downsides are:
* Since we are assuming fixation isn't an option, we must also assume no cryoprotection, so there will be ice crystals
* In fact, traditional freeze-drying techniques favor big, rather than small ice crystals, because otherwise the drying process takes too long.

We must, therefore, take a closer look at the damage inflicted during straight freezing, and to what extent it may lead to information loss.

In the second case, it's an interesting technique, in combination with sugar mixture protection. A downside is that the resulting specimen is not robust against moisture or other environmental factors, so that's something to take into account for packaging and, maybe, coating procedures.

Another reason to opt for freeze-drying would be if the brain already arrives in the frozen state for whatever reasons. Then it wouldn't be advisable to thaw it. In that case, the safest route would probably be a combination of freeze-drying and vapor fixation. But it's better to avoid that situation in the first place.

## Vacuum drying
Vacuum drying is a similar technique to freeze-drying, but it's done above the freezing point of water. The main advantages are the absence of ice crystals, and potentially shorter processing times. Since water evaporation cools the specimen, heat must be supplied to avoid freezing. If heat transfer isn't fast enough, the vacuum quality must be lowered (some pressure must be allowed) accordingly. In a vacuum there's no significant convective heat transfer, most is either conductive or radiative. Conductive heat transfer has the disadvantage of being a surface phenomenon. A "dry cake" tends to form in the contact zones, while the interior remains moist for much longer. This dry cake usually has a much lower heat conductivity, which makes matters worse. For that reason, radiative heat transfer is a frequent strategy. This is usually accomplished through microwave heating. Presumably infrarred light would be an improvement over conductive heating, but it can't transfer heat deep into thick specimens nearly as effectively as microwaves.

More information:
* [Vacuum Drying: Basics and Application](https://www.researchgate.net/publication/283088611_Vacuum_Drying_Basics_and_Application)

## Freeze substitution
Freeze substitution is mainly a fixation technique for small samples in the context of electron microscopy, but there's also some literature about its use in whole organs.

The first step is to freeze/vitrify the tissue with the best quality available. Then the specimen is immersed at low temperatures (usually -80 or -90ºC, to avoid recrystalization) into a bath of acetone with osmium tetroxide (other organic solvents and fixatives are sometimes used). As the acetone slowly solubilizes and replaces the water, the osmium tetroxide ensures fixation of lipids and also proteins, nucleic acids and other relevant biomolecules. Then usually the organic solvent is replaced by an embedding medium such as thermosetting polymer resin.
More information:

For small samples:

* [Brief Introduction to Freeze Substitution](https://www.leica-microsystems.com/science-lab/brief-introduction-to-freeze-substitution/)
* [HIGH PRES­SURE FREEZ­ING, FREEZE-SUB­STI­TU­TION](https://www.helsinki.fi/en/infrastructures/electron-microscopy/high-pressure-freezing-freeze-substitution)
* [Freeze-substitution protocols for improved visualization of  membranes in high-pressure frozen samples](https://www.researchgate.net/publication/9075271_Freeze-substitution_protocols_for_improved_visualization_of_membranes_in_high-pressure_frozen_samples)
* [Freeze-Substitution and Freeze-Drying](https://link.springer.com/chapter/10.1007/978-3-642-72815-0_7)

For whole organs:

* [DEHYDRATION OF MACROSCOPIC SPECIMENS BY FREEZE SUBSTITUTION IN ACETONE](http://journal.plastination.org/archive/jp_vol.02.2/jp_vol.02.2_02-12.pdf)


## High hydrostatic pressure for faster formaldehyde diffusion and lower fixation temperatures

High pressures (500-1000 bar) have some interesting effects that may be relevant.
* They increase the penetration rate of formaldehyde (and possibly other fixatives).
* They lower the melting point of water, so that tissues can be stored at lower temperatures without freezing, which gives more time for fixation.
* This lower melting point is the basis of **pressure-shift freezing**, which is a very fast freezing technique. Small-crystal freezing or vitrification can be the first step of a chemopreservation protocol involving, for instance, **freeze-substitution**. **Freeze-drying** would be another option, but it can be very slow without large ice crystals.

According to [a study on rat hearts](https://www.ncbi.nlm.nih.gov/pubmed/29395085), the best results are obtained at pressures no higher than 41 MPa (410 bar), which lowers the melting point to -4ºC. At 60 MPa (-6ºC) there was extensive edema, and at 78 MPa (-8ºC) there was significant morphological disruption.

More information:

* [Elevated Pressure Improves the Rate of Formalin Penetration while Preserving Tissue Morphology](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2962427/)
* [Preservation of rat hearts in subfreezing temperature isochoric conditions to - 8 °C and 78 MPa.](https://www.ncbi.nlm.nih.gov/pubmed/29395085)


## Convection-enhanced delivery
This technique is used to deliver medicine such as chemotherapy drugs directly into the brain parenchima through a catheter, but presumably it can be adapted for bulk flow of fixatives. Reported infusion rates are **from 0.1 up to 10 uL/min, 5 being quite typical**. **Taking 10 uL/min**, this would mean 600 uL/h, 14400 uL/d, 100800 uL/week, that is some 100 mL/week, so presumably, if the brain volume is around 1500 mL, we would need some **15 catheters to complete fixation in a week**. It would be some **30 catheters** if we take the more conservative value of **5 uL/min**.

* [Mehta, 2017: Convection-Enhanced Delivery](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5398992/)
* [Lewis, 2012: Ultrasound-assisted convection-enhanced delivery to the brain in vivo with a novel transducer cannula assembly](https://thejns.org/view/journals/j-neurosurg/117/6/article-p1128.xml)

## Ultrasound-accelerated fixation

Quoting from [Chu, 2004](https://www.nature.com/articles/3800354):

>Formalin fixation and paraffin embedding are conventional tissue preservation and processing methods used for histologic diagnosis in over 90% of cases. However, formalin fixation has three disadvantages: (1) slow fixation (16–24 h) hinders intraoperative decision making, (2) slow quenching of enzymatic activity causes RNA degradation, and (3) extensive molecule modification affects protein antigenicity. Applying high-frequency, high-intensity ultrasound to the formalin fixative cuts fixation time to 5–15 min. Fixation of various tissues such as lymph node, brain, breast, and prostate suggests that, compared to the conventional method, implementation of ultrasound retains superior and more uniform tissue morphology preservation. Less protein antigenicity is altered so that rapid immunohistochemical reactions occur with higher sensitivity and intensity, reducing the need for antigen retrieval pretreatment. Better RNA preservation results in stronger signals in in situ hybridization and longer RNA fragments extracted from fixed tissues, probably due to rapid inhibition of endogenous RNase activity. Molecules extracted from ultrasound-fixed tissues are of greater integrity and quantity compared to conventionally fixed tissues, and thus better support downstream molecular analyses. Overall, ultrasound-facilitated tissue preservation can provide rapid and improved morphological and molecular preservation to better accommodate both traditional and molecular diagnoses.

Ultrasound-accelerated delivery (of nonfixating chemicals) has been tried in combination with **convection-enhanced delivery** with good results (see [Lewis, 2012](https://thejns.org/view/journals/j-neurosurg/117/6/article-p1128.xml)).

For further commentary see technique #5 in the blog entry [Seven approaches for accelerating immersion fixation in brain banking](https://brainslab.wordpress.com/2019/06/26/six-approaches-for-accelerating-immersion-fixation-in-brain-banking/)

* [Chu, 2004: Ultrasound-accelerated formalin fixation of tissue improves morphology, antigen and mRNA preservation](https://www.nature.com/articles/3800354)
* [Lewis, 2012: Ultrasound-assisted convection-enhanced delivery to the brain in vivo with a novel transducer cannula assembly](https://thejns.org/view/journals/j-neurosurg/117/6/article-p1128.xml)

## Embedding

Long-term storage of histological specimens at room temperature is usually done through a protective embedding, so that they are mechanically locked in place, protected from the air and also ready for various microscopy techniques. So it's important that slices can be cut with a microtome, unless the embedding is extractable and can be replaced by a more suitable one in small samples, or samples can be explored in some other way, or we simply decide to give up the ability to directly assess ultrastructure preservation quality.

Some criteria to consider are:

* Are all important biomolecules retained (Vs washed out. The main problem is with lipids)?
* Is ultrastructure well preserved? (biomolecules might be preserved but tissues scrambled, and OTOH, the may be lost but their shapes retained)
* How hard is it to assess preservation quality in individual specimens? (can we easily cut slices for EM? are we limited to EM or can we also do IHC and the like? can we somehow get whole block access for tagging, in small samples, or only the surface of the slice? can we do expansion microscopy in those samples? )

### Protective hydrogel

This can't be considered by itself a full long-term embedding, but it protects the ultrastructure against a number of further treatments, and it's worth exploring either as a long-term embedding, either by itself (after room-temperature drying) or after a second round of hydrogel formation and then drying, or after infiltration with an extractable medium like PEG, or maybe PVA.

The best current example is SHIELD:

[Protection of tissue physicochemical properties using polyfunctional crosslinkers; Park et al, 2018](https://www.nature.com/articles/nbt.4281)

### Resin embedding

This is a very common embedding technique in which a monomer infiltrates the specimen and it's later polymerized by raising the temperature (up to 37-60ºC, depending on the polymer), or at lower temperatures for small tissue blocks if the resin allows it, either through UV (or sometimes blue light) or using an "accelerator".

Resin embedding was one of the techniques competing for the BPF prize, eventually won by the ASC technique. The resin embedding team was led by [Shawn Mikula](https://github.com/ultrastructural-preservation/chemopreservation/wiki/Mikula).

For or purposes, we can distinguish these groups:

* **Nonaqueous resins:** They polymerize directly from a monomer mixture with very little solvent present. Some of them tolerate some water in the previous dehydration step, or they can be freely mixed with water, but infiltration is completed in a 100% monomer mixture, free of water or other non-polymerizable solvents. In fact, in some cases, before the final infiltration, the oganic solvent is replaced with an "intermediate solvent" such as ethylene oxide which can polymerize and become integrated in the solid resin. They **tend to remove all lipids** unless complex and expensive postfixation steps (osmium tetroxide, uranyl acetate, etc) are taken. They can be (see [Gang, 2017](https://www.frontiersin.org/articles/10.3389/fnins.2017.00121/full)):
  * **Hydrophobic:** Typically epoxy resins like **Araldite** and **Epon-812** (or Epon-812 substitutes like [EMbed 812](https://www.emsdiasum.com/microscopy/technical/datasheet/14120.aspx)). Very popular for EM. They need full dehydration with an organic solvent like acetone or ethanol. Some examples are:
    * [MMA](https://www.emsdiasum.com/microscopy/products/embedding/technovit.aspx)
    * [Hydrophobic Lowicryl resins (Lowicryl HM20 and HM23)](https://www.emsdiasum.com/microscopy/technical/datasheet/14330b.aspx)
  * **Hydrophilic (or water-soluble), nonaqueous:** Typically **acrylic resins**, although there are **some epoxy resins** too.
    * **Acrylic resins:** They tolerate some residual water in the tissue, but lipid extraction is usually high anyway, either because some 70% dehydration with organic solvent is required, or because the resin itself dissolves the lipids. The presence of water simply helps avoid protein denaturation, which is useful for IHC. Moreover, the hydrophilic surface of acrylic resins is better for IHC than the surface of hydrophobic resins, so it seems their relatively high popularity is mostly about the proteins rather than the lipids. Some of these resins can be cured at very low temperatures (-60 to -80ºC for the lowicryls), which may lead to low lipid extraction, but this requires UV or blue light, which doesn't scale easily to whole organs. According to some sources, many (most?) modern **acrylic resins** are based on **2-hydroxyethyl methacrylate (AKA glycol methacrilate, GMA or HEMA)** combined with other components (see [Gerrits, 2013: Glycol Methacrylate Embedding for Light Microscopy: Basic Principles and Trouble-Shooting](https://www.tandfonline.com/doi/abs/10.1179/his.1996.19.4.297)). Some examples of acrylic resins are:
      * [LR White](https://www.emsdiasum.com/microscopy/technical/datasheet/14380_LR_white.aspx) , which is 90% [Polyhydroxy di-ethoxylated bisphenol-A dimethacrylate](https://www.agarscientific.com/media/import/sdAGR1280,_AGR1281,_AGR1282_-_LR_White_Resin,_Catalysed_(GB).pdf)
      * [GMA](https://www.emsdiasum.com/microscopy/products/embedding/technovit.aspx)
      * [Hydrophilic Lowicryl resins (Lowicryl K4M, K11M)](https://www.emsdiasum.com/microscopy/technical/datasheet/14330b.aspx).
    * **Water-soluble, nonaqueous epoxies:**
      * [**Durcupan**](https://github.com/ultrastructural-preservation/chemopreservation/wiki/Durcupan) (confirmed to have low lipid extraction)
      * [Quetol-651](https://www.emsdiasum.com/microscopy/technical/datasheet/14640.aspx) (low viscosity, useful to lower the viscosity of other resins)
      * Aquon (water-soluble phase of Epon-812, not available commercially)  
* **Aqueous resins:** these are water-soluble resins that **don't require any organic solvents and don't extract the lipids much either, in part because large amounts of water remain even during polymerization**. They polymerize into an hydrogel that must subsequently be dried. The main examples are:
  * **Cross-linked with glutaraldehyde**
    * [GACH](https://github.com/ultrastructural-preservation/chemopreservation/wiki/GACH)
    * [PAM (polyacrylamide)](https://github.com/ultrastructural-preservation/chemopreservation/wiki/PAM)
  * **Aqueous epoxies** 
    * **[Protective hydrogel used as resin](https://github.com/ultrastructural-preservation/chemopreservation/wiki#protective-hydrogel)** (not confirmed for drying, but very likely to work)
  * **Prepolymerized resins** (I don't know how they penetrate the cells, but their use is documented)
    * [PVA (polyvinyl alcohol)](https://github.com/ultrastructural-preservation/chemopreservation/wiki/PVA)


In normal laboratory use, much attention is given to factors like:

* **Hydrophilic or hydrophobic:** for IHC, hydrophilic surfaces work better, which usually means acrylic rather than epoxy resins. For EM it doesn't matter. It may seem that we should prefer an acrylic resin for more versatile microscopy, but given considerations such as lipid extraction and 3D access to tissue samples, it's not so simple.
* **Viscosity, especially at low temperatures:** the more viscous, the slower to infiltrate. It matters for large specimens, so we do care about it, but again, other factors may become more critical.
* **Lowest temperatures for infiltration and polymerization:** a low infiltration temperature usually leads to less lipid loss and protein denaturation and better ultrastructure. For best results, polymerization should also be done at low temperature, usually via UV light or blue light.
* **Cross-linking Vs non-crosslinking**: cross-linking resins like **Lowicryl K4M, LR White, and Lowicryl HM20** have good cutting performance under the microtome. Non-cross-linking resins like **GMA and MMA** have poor cutting performance (see [Gang, 2017](https://www.frontiersin.org/articles/10.3389/fnins.2017.00121/full)).
* **Immunoreactivity**: polar, hydrophilic resins seem best for IHC microscopy.
* **Protein fluorescence preservation**: This is a desirable characteristic especially for nondestructive 3D imaging of large cleared tissue blocks.

Compared to other acrylic resins like **LR WHITE**, **GMA** has been shown to combine **better protein fluorescence preservation** with similarly low viscosity (resulting in high penetration) and good **IHC** characteristics (see [Yang, 2013](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0060877)). 

For our purposes, there's no easy way to send this light deep into the tissues, so we would have to heat up the specimen. That's not as bad as to negate the benefit of low-temperature dehydration and infiltration, but it still leads to important loss of lipids, depending on what other measures are taken to preserve them, and it's often correlated with worse ultrastructure preservation (probably due to the loss of lipids). It's also worth mentioning that **osmium tetroxide**, besides being prohibitively expensive and very toxic, interferes with **IHC**, so it really should be avoided, which makes the loss of lipids more pronounced.

In low-temperature acrylic embedding protocols for IHC, instead of **osmium tetroxide**, membranes are stabilized with uranyl acetate, which has its own problems, like being heavily regulated as a radioactive material. There are some substitutes for **uranyl acetate** as a stain, but for membrane stabilization purposes it's not so easy. It's been reported that a **TA (tannic acid)** solution bath, followed by the addition of **PTA (phosphotungstic acid)** in the dehydration medium (cold ethanol) can lead to good lipid retention in the LR White acrylic resin ([Sakai, 2005](https://pubmed.ncbi.nlm.nih.gov/16505580/)). The problem is that both are slow to diffuse in the tissues, being usually limited to specimens of less than 1cm (see [Chen, 2018](https://bmcmedimaging.biomedcentral.com/articles/10.1186/s12880-018-0280-6)). 

All things considered, deep subzero temperature infiltration (far below 0ºC) does't seem practical for large specimens like a human brain. Instead, it seems that the first step should embedding in an aqueous hydrogel, and then dry this gel either directly or after adding further aqueous media.

That said, non-polar, hydrophobic resins like **Lowicryl HM20** and **DER 332** have been used for embedding and subsequent 3D optical microscopy of delipidated, tissue-cleared whole mouse brains with great results. For instance:

* [Nie, 2020: Fast, 3D Isotropic Imaging of Whole Mouse Brain Using Multiangle‐Resolved Subvoxel SPIM](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7001627/), using:
  * "A specific formulated resin" (DER 332): [Becker, 2014: Reduction of Photo Bleaching and Long Term Archiving of Chemically Cleared GFP-Expressing Mouse Brains](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0114149). In this study the clearing protocol used THF and DBE as described in [Becker, 2012: Chemical Clearing and Dehydration of GFP Expressing Mouse Brains](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0033916)
  * The a-uDisco clearing protocol: [Li, 2018: Optimization of GFP Fluorescence Preservation by a Modified uDISCO Clearing Protocol](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6104128/)
* [Gang, 2017: Embedding and Chemical Reactivation of Green Fluorescent Protein in the Whole Mouse Brain for Optical Micro-Imaging](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5349086/). The choice of the Lowicryl HM20 resin is guided by:
  * [Nanguneri,2012: Three-Dimensional, Tomographic Super-Resolution Fluorescence Imaging of Serially Sectioned Thick Samples](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3360663/)

This is summarized in the following image. Notice that the arrows mark references between studies, not protocol step sequences.


![Two clearing and embedding protocols for whole mouse brains, one for resin DER 332, one for Lowicryl HM20](https://user-images.githubusercontent.com/54045250/91181748-9af90180-e6e9-11ea-8b31-31250859be35.png)

_**Note**: [Nanguneri, 2012](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3360663/) describes **Lowicryl HM20** as a **hydrophilic resin** but that contradicts [Gang, 2017](https://www.frontiersin.org/articles/10.3389/fnins.2017.00121/full) and [Lowicryl technical datasheets](https://www.emsdiasum.com/microscopy/technical/datasheet/14330b.aspx), and at some point it says "The ribbons obtained were mounted on coverslips which were made hydrophilic by treatment with a mixture of 1∶1 sulphuric acid and hydrogen peroxide." so it's **probably a typographical error**._

The above examples don't use involve post-embedding IHC, but there's also documented use of **Lowicryl HM20** for immunoelectron microscopy (see [Anderson, 1991: A rapid method for the preparation of yeast for immunoelectron microscopy using Lowicryl HM-20](https://pubmed.ncbi.nlm.nih.gov/1886000/)).

More sources:

* [Daneshpouy, 2003: Histochemical and immunohistochemical protocols for routine biopsies embedded in Lowicryl resin](https://www.tandfonline.com/doi/abs/10.1080/10520290312120007)
* [Yang, 2013: Development of a Plastic Embedding Method for Large-Volume and Fluorescent-Protein-Expressing Tissues](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0060877)


### Paraffin embedding
> In this procedure, tissue is dehydrated through a series of graded ethanol baths to displace the water, and then infiltrated with wax. The infiltrated tissues are then embedded into wax blocks. Once the tissue is embedded, it is stable for many years.

> The most commonly used waxes for infiltration are the commercial paraffin waxes. A paraffin max is usually a mixture of straight chain or n-alkanes with a carbon chain length of between 20 and 40; the wax is a  solid at room temperature but melts at temperatures up to about 65°C or 70°C. Paraffin wax can be purchased with melting points at different temperatures, the most common for histological use being about 56°C–58°C, At its melting point it tends to be slightly viscous, but this decreases as the temperature is increased. The traditional advice with paraffin wax is to use this about  2°C above its melting point. To decrease viscosity and improve infiltration of the tissue,  technologists often increase the temperature to above 60°C or 65°C in practice to decrease viscosity.

Source: [Paraffin Processing of Tissue](https://www.protocolsonline.com/histology/sample-preparation/paraffin-processing-of-tissue/)

### Sugar mixture embedding
Many sugars and sugar-alcohols as useful as **lyoprotectants** (substances that protect cell membranes and other structures against dehydration). By "sugar mixture embedding" we simply mean dehydration to a solid state (through air drying, vacuum drying or freeze-drying ) in the presence of enough lyoprotectant sugars and/or sugar-alchohols to provide both chemical protection and significant structural support against tissue shrinkage. At least the chemical protection part is amply discussed in the available literature.

For instance, disacarides like **trehalose** and **saccharose** seem very effective as **lyoprotectants** for freeze-drying, as well as **cryoprotectants** for cryogenic storage of tissues. The main problem is the difficulty to get them into cell membranes, assuming lipids are preserved.

An interesting quote from [Zhang, 2017](https://www.nature.com/articles/s41598-017-06542-z):

>Freeze-drying requires use of specific protectants to stabilize biomolecules during both freezing and drying. Examples include **non-reducing disaccharides** such as **sucrose** and **trehalose**. These sugars have good **glass-forming** properties [20, 21], and can replace hydrogen bonds of water with biomolecules upon dehydration [22]. A glass is a highly viscous state in which cellular structures are embedded while simultaneously molecular mobility and damaging reactions are slowed down [23,24,25]. Glasses composed of single compounds or mixtures display a characteristic glass transition temperature below which viscosity drastically increases. The glass transition temperature (Tg) of sugars is dependent on the molecular weight of the sugar as well as intermolecular interactions. Generally, the Tg of sugars increases with increasing molecular weight. Among the disaccharides, **trehalose has an anomalously high glass transition temperature of nearly 60 °C higher than that of sucrose** which has the same molecular weight. Macromolecules, such as albumin and hydroxyethyl starch, can be added to freeze-drying formulations to increase the Tg and storage stability [26,27,28]. Water acts as a plasticizer and decreases the glass transition temperature of freeze-dried samples. The glass transition temperature and hence storage stability is dependent on the residual moisture content after freeze-drying [29].
>
>One of the challenges with using sugars for freeze-drying of cells is to load the cells with sugars for intracellular protection [8, 30]. We have recently shown that **cells actually take up trehalose if exposed to freezing**. This occurs by membrane imperfections that are caused by freezing-induced membrane phase transitions [31, 32]. In a variety of studies, we have shown that freezing-induced trehalose uptake coincides with good cryosurvival of cells [31, 33, 34].

More information:

* [Bissoyi, 2016: Recent Advances and Future Direction in Lyophilisation and Desiccation of Mesenchymal Stem Cells](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5002305/)
* [Boi, 2016: Disaccharides Protect Antigens from Drying-Induced Damage in Routinely Processed Tissue Sections](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4810794/)
* [Vasquez-Rivera, 2018: Use of sucrose to diminish pore formation in freeze-dried heart valves](https://www.nature.com/articles/s41598-018-31388-4)
* [Weng, 2016: Effects of Water on Structure and Dynamics of Trehalose Glasses at Low Water Contents and its Relationship to Preservation Outcomes](https://www.nature.com/articles/srep28795)
* [Zhang, 2017: Freeze-drying of mammalian cells using trehalose: preservation of DNA integrity](https://www.nature.com/articles/s41598-017-06542-z)

### PEG (polyethylene glycol, AKA carbowax, macrogol) embedding
PEG embedding is an interesting alternative to paraffin embedding. Since PEG is water-soluble, there's no need to use solvents that may damage cell membranes. Also, for the same reason, residual water is presumably captured by the embedding medium instead of being excluded from it and kept close to the tissue, as it happens with paraffin. This might reduce the long-term risk of hydrolysis triggered by residual humidity. It has been [tested on brain tissue](https://www.ncbi.nlm.nih.gov/pubmed/6188002) with possitive results. There's also a report on its use [combined with a water-insoluble polyvinyl acetate resin](https://www.tandfonline.com/doi/abs/10.3109/10520296609116308?journalCode=ibih19).

## Slicing
Slicing is an extreme, radical option that should only be considered in two situations:
* Even after every other trick has been tried, fixation is known to be too slow to prevent a dangerous level of autolysis, and the damage from freezing is considered worse than that from slicing, or freezing is rejected for some other reason
* The whole brain has been stabilized (fixed or frozen) but it turns out to be too thick for room-temperature, solid-state chemopreservation to be practical (dehydration and/or embedding are self-limiting, or they are so exceedingly slow that they start to resemble long-term storage, with the associated increase in cost, risk and gradual deterioration).

Depending on the number of slicing, a significant amount of brain tissue is directly removed by the blade, and a much greater amount of neurons, while not directly dragged away, will inevitably suffer extreme damage in their dendrites and/or axon, which may accelerate other destructive processes.

The tool of choice is the [vibratome](https://en.wikipedia.org/wiki/Vibratome). Slicing should probably be done at low temperatures (1-4ºC) to harden the tissue and delay autolysis.

Presumably (no directly relevant studies found so far), slow cutting in an aldehyde bath would ensure that only fixed portions of tissue are sectioned. Because fixative penetration [slows down with depth](https://www.cambridge.org/core/services/aop-cambridge-core/content/view/28D59C7CCB0AD2136AD69948074907FC/S1551929500058491a.pdf/div-class-title-penetration-rates-of-formaldehyde-div.pdf) (**t=(d/K)^2** _, where t is time, d is depth and K is a constant_), fixation is relatively fast in the first few microns around the cutting edge, even if it's slow for the specimen as a whole.

More information:

* [Prolonged life of human acute hippocampal slices from temporal lobe epilepsy surgery](https://www.nature.com/articles/s41598-018-22554-9)


## Microscopy

Microscopy is an essential feedback tool to judge and compare the quality of each tissue preservation protocol. The ability to observe ultrastructural details becomes even more relevant when viability tests are no longer applicable, as is normally the case with chemopreservation.

The default choice, because of its high resolution combined with good speed and field width, seems to usually be some form of **electron microscopy**. **FIB-SEM (Focused Ion Beam Scanning Electron Microscopy)** ([Knott, 2008](https://www.jneurosci.org/content/28/12/2959)) seems to be the "gold standard" of EM techniques when it comes to tracing the connectome while examining neuronal ultrastructure. It was used by the [BPF](https://www.brainpreservation.org/) for its [Brain Preservation Prize](https://www.brainpreservation.org/tech-prize/). The sample is destructively scanned one layer at a time, each layer removed through a focused beam of (usually gallium) ions. For more information, see [Aldehyde Stabilized Cryopreserved Pig Brain Evaluation Images](https://www.brainpreservation.org/aldehyde-stabilized-cryopreserved-pig-brain-evaluation-images/).

Still, it would be highly desirable to test and validate alternatives to electron microscopy which are **cheaper and more convenient**, but sufficently precise to at least obtain preliminary results that can be useful in screening a wide variety of preservation protocols. For instance, optical microscopy is [sometimes used](https://www.frontiersin.org/articles/10.3389/fmed.2018.00031/full) to evaluate the preservation of myelin sheaths around axons.

In fact, moving on to more powerful kinds of optical microscopy, **superresolution optical microscopy** combined with [immunohistochemical (IHC)](https://en.wikipedia.org/wiki/Immunohistochemistry) techniques like [immunofluorescence](https://en.wikipedia.org/wiki/Immunofluorescence), that is, the use of antibodies and fluorescent tags for protein recognition, is becoming increasingly popular, especially in combination with [tissue clearing](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5336404/), which makes it possible to explore big tissue blocks without sectioning.

Furthermore, IHC is also relevant to EM, through the use of [immunogold staining (IGS)](https://en.wikipedia.org/wiki/Immunogold_labelling).

For those reasons, **the compatibility of a preservation protocol with IHC should be a big factor to consider, given its impact on preservation quality feedback**.

For optimal IHC compatibility, it's important that proteins suffer as **little denaturation** as possible. Also, the type of embedding medium is important, since **the hydrophilic surfaces of many acrylic resins like LR White and Lowicryl K11M are better for IHC** than the hydrophobic surfaces of epoxy resins like Epon, very popular for EM. One reason for this is that the latter don't let antibodies reach into them to access the proteins right below the surface, but also they tend to react inespecifically with the antibodies themselves. This problem is addressed via superficial treatments like ["etching"](https://journals.sagepub.com/doi/full/10.1177/002215540104900313), but it's much better to have a IHC-friendly surface in the first place.

We can generally distinguish the following levels of microscopy-friendliness in preservation protocols:

1. Surface access without immunoreactivity: only compatible with traditional EM.
2. Surface access with immunoreactivity: like [1] but also with immunofluorescence microscopy and immunogold EM.
3. Optical 3D observability (cleared and embedded in hard resin): like [2] but also with 3D microscopy (but not 3D staining).
4. 3D accesibility (dried hydrogel): like [3] but also accessible for 3D IHC staining.
5. Expansibility (embedding in dried expansion microscopy hydrogel): like [4] but also with expansion microscopy.

An ideal protocol would be somewhere between [2] and [4] (included). Level [1] seems too limiting and level [4] may make the choice of embedding medium too narrow.


### In vivo staining

Some microscopy techniques commonly used for reasearch require either virus infection of GMO model animals expressing fluorescent protein in their neurons. Of course, this isn't likely to apply to biostasis patients, so it's possible that some protocols are validated in model animals but can't be assessed in human patients as effectively unless an alternative microscopy technique is developed.

For more information:

* [Hagendorf, 2015: Recombinant Fluorescent Rabies Virus Vectors for Tracing Neurons and Synaptic Connections](https://pubmed.ncbi.nlm.nih.gov/26631133/)
* [Yang, 2013: Development of a Plastic Embedding Method for Large-Volume and Fluorescent-Protein-Expressing Tissues](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0060877)

### Tissue clearing

Tissue clearing is already mentioned in other sections of this document. It's a family of microscopy techniques that involve equilibrating the refraction index of tissues with that of the surrounding medium, so that light scattering is minimized. It usually **(especially for thick samples)** involves the **loss of lipids**, so unless this loss is considered acceptable, their main relevance is for the analysis of biopsies or the experimental evaluation of protocols in non-patients, but there's literature on their use, not just for liquid and hydrogel embedding media but also for embedding in solid resins, and for whole mouse brains, so that's something to keep an eye on. It would allow nondestructive optical evaluation of at least some of the preserved brain tissue.

As examples of cleared tissues embedded in solid resin, see [Nie, 2020](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7001627/) and [Gang, 2017](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5349086/), already mentioned in the [resin embedding](https://github.com/ultrastructural-preservation/chemopreservation/wiki#resin-embedding) section, for more information.

Regarding lipid-preserving tissue clearing and their limitations, see for instance this quote from [Ariel, 2017](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5336404/):

> **High RI aqueous solutions**
>These methods immerse the sample in aqueous solutions that have RIs in the 1.44–1.52 range, matching the average RI of most tissues. **The main advantages of this family of methods are technical simplicity and lipid-preservation (making them compatible with lipid stains)**. The disadvantage is that clearing is **prohibitively slow and not as effective for big samples**. As a result, methods in this category are mainly used to clear small samples, such as slabs of tissue, organoids, or insects. Successful applications include imaging neural spheres 100 μm in diameter (ClearT2, (Boutin and Hoffman-Kim, 2015)) and slabs of brains 1–2 mm thick (TDE immersion, (Aoyagi et al., 2015; Costantini et al., 2015)). While there are commercial options in this family of methods (FocusClear, RapiClear), they are extremely expensive. An exciting new method in this family is SeeDB2 (Ke et al., 2016), which has been used for superresolution imaging of neurons 100 μm deep in brain slices (Figure 2).

### Expansion microscopy

> Expansion microscopy (ExM) is a sample preparation tool for biological samples that allows investigators to identify small structures by expanding them using a polymer system.[1] The premise is to introduce a polymer network into cellular or tissue samples, and then physically expand that polymer network using chemical reactions to increase the size of the biological structures. Among other benefits, ExM allows those small structures to be imaged with a wider range of microscopy techniques. It was first proposed in a 2015 article by Fei Chen, Paul W. Tillberg, and Edward Boyden.[2] Current research allows for the expansion of samples up to 16x larger than their initial size.[3] This technique has been found useful in various laboratory settings, such as analyzing biological molecules. ExM allows researchers to use standard equipment in identifying small structures, but requires following of procedures in order ensure clear results.

Source: [Wikipedia entry for "Expansion Microscopy"](https://en.wikipedia.org/wiki/Expansion_microscopy)

More information:

* [Q&A: Expansion microscopy](https://bmcbiol.biomedcentral.com/articles/10.1186/s12915-017-0393-3)
* [expansionmicroscopy.org](http://expansionmicroscopy.org/)

Since expansion microscopy requires embedding in the expandible polymer (usually [sodium polyacrylate](https://en.wikipedia.org/wiki/Sodium_polyacrylate)), **it doesn't seem compatible** with most forms of [resin embedding](https://github.com/ultrastructural-preservation/chemopreservation/wiki#resin-embedding). Instead, it seems we would have to use for long-term storage either an extractable medium, or the expandible polymer itself. In the latter case, we would have to either dry the polymer directly, or add an extractable medium for additional structural support and then dry it. This possibility seems worth exploring. The obvious extractable media are **PEG** and **sugar mixtures**, but non-cross-linking resins may be an option, depending on their solubilities. For instance, **PVA plasticized with glycerol** seems a good candidate, since it's aqueous (therefore lipid-preserving), with relatively low but nonzero solubility in warm water (somewhat more in DMSO), and it has been [tested in cat-sized brains](https://journals.sagepub.com/doi/pdf/10.1177/10.3.341).

Expansion microscopy has been combined with [LSFM (Light sheet fluorescence microscopy)](https://en.wikipedia.org/wiki/Light_sheet_fluorescence_microscopy) to obtain amazingly detailed 3D maps of the fruit fly brain.

More information: [Thanks to rapid, 3D imaging, anyone can tour the fly brain](https://news.berkeley.edu/2019/01/17/thanks-to-rapid-3d-imaging-anyone-can-tour-the-fly-brain/)

# Resources
* [Brain Preservation foundation](https://www.brainpreservation.org/)
* [Seven approaches for accelerating immersion fixation in brain banking](https://brainslab.wordpress.com/2019/06/26/six-approaches-for-accelerating-immersion-fixation-in-brain-banking/)
* [Aschwin de Wolf, 2013: Chemical Brain Preservation and
Human Suspended Animation](https://www.alcor.org/Library/html/chemopreservation2.html)
