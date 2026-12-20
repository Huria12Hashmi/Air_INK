# AirInk

**Can polluted air become ink?** This repository holds the design of a three-layer biological air-treatment cascade, with genome-scale metabolic modelling of the final layer: an engineered cyanobacterium that turns CO₂ and light into two pigments, orange (β-carotene) and black (melanin). Layers 1 and 2 are represented only by literature rate constants.

Everything here is a model-based prediction. I did the whole project without wet-lab access, so the evidence is the model itself, how carefully it was checked, and how openly its mistakes are documented.

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Huria12Hashmi/Air_INK/blob/main/notebooks/AirInk_pipeline.ipynb)
![MEMOTE](https://img.shields.io/badge/MEMOTE-77.5%25-green)
![License](https://img.shields.io/badge/license-MIT-blue)

## The idea


Air pollution is a mixture, so one organism can't clean it. The design gives each organism the part of the job it is good at:

![AirInk cascade](docs/system_cascade.png)

| Layer | Organism | Job | Kinetics |
|---|---|---|---|
| 1 | *Marinobacter* sp. | volatile organic compounds | k = 0.12 h⁻¹, measured on toluene (Berlendis et al., 2010) |
| 2 | *Sulfuricella denitrificans* | sulfur compounds | k = 0.50 h⁻¹, **surrogate** from *Pseudomonas* sp. C27 (Xu et al., 2016) |
| 3 | engineered *Synechocystis* sp. PCC 6803 | CO₂ → orange + black pigment | genome-scale model (this repo) |

I could not find a published rate constant for *Sulfuricella*, so Layer 2 borrows one from a different sulfide-oxidiser. Treat that number as a placeholder with a citation, not a measurement.

## What the model predicts

Built on iJN678 (Nogales et al., 2012) with a literature-derived autotrophic medium (Kugler & Stensjö, 2023).

| Quantity | Value |
|---|---|
| Growth rate | 0.079 h⁻¹ (doubling time about 8.8 h) |
| Model size | 871 reactions, 800 metabolites, 623 genes |
| MEMOTE score | 77.5% |
| β-carotene (orange), max at zero growth | 0.0925 mmol gDW⁻¹ h⁻¹, 49.7 mg gDW⁻¹ h⁻¹ |
| Eumelanin tetramer (black) | 0.1156 mmol gDW⁻¹ h⁻¹, 68.3 mg gDW⁻¹ h⁻¹ |
| Pyomelanin tetramer (black) | 0.1156 mmol gDW⁻¹ h⁻¹, 75.7 mg gDW⁻¹ h⁻¹ |

![Orange vs black tradeoff](results/orange_eumelanin_tradeoff.png)

The four curves are close to parallel, which suggests orange and black compete for a shared pool of carbon and reducing power rather than for growth. In practice, the colour ratio could be tuned without much effect on the growth rate. That is a prediction from the model, not something I have measured.

The model is **photon-limited, not carbon-limited**. More light would raise output; more CO₂ would not.

## Run it yourself

1. Download `iJN678.xml` from [BiGG Models](http://bigg.ucsd.edu/models/iJN678). It isn't redistributed here.
2. Open `notebooks/AirInk_pipeline.ipynb` in Google Colab (the badge above).
3. Runtime → Run all, and upload `iJN678.xml` when asked.

The notebook rebuilds the engineered model, runs FBA, FVA, flux sampling, the tradeoff analysis and the knockout screen, and checks that every added reaction is mass-balanced. The finished model is in `model/AirInk_v4_model.xml`.

## Repository layout

```
notebooks/     the full reproducible pipeline (Colab)
model/         final engineered SBML model
results/       MEMOTE report, summary table, tradeoff data and figure
structural/    AlphaFold2 models of the tyrosinase and the DynaMut2 results
docs/          figures used in this README
```

## Things that went wrong (and what they taught me)

I'd rather show these than hide them. Each one would have silently produced a believable but wrong answer.

- **Wrong growth mode.** iJN678 ships with a *heterotrophic* biomass objective as its default. Autotrophic runs need `BIOMASS_Ec_SynAuto` set explicitly.
- **A constraint with a back door.** I limited CO₂ uptake but left bicarbonate open. The two interconvert, so the model ignored my limit and grew at 0.175 h⁻¹. Closing the back door fixed it.
- **A placeholder that became a result.** My first CO₂ bound was a guess. Replacing it with the published value for this exact model changed the binding constraint from carbon to light.
- **Carbon from nowhere.** My first version of the Pantoea carotenoid reactions was not mass-balanced and created carbon out of nothing. A mass-balance check caught it. Balanced properly, the cassette adds nothing over iJN678's native pathway, which already makes β-carotene.
- **A knockout that wasn't safe.** Knocking out glycogen synthesis made growth impossible, because glycogen is part of the biomass equation. It is throttled instead.
- **Monomers are not polymers.** Treating melanin as a single precursor molecule overestimated yield by 15% (eumelanin) and 11% (pyomelanin). Modelling real tetramers corrected this.

One consequence worth noting: the eumelanin route loses a CO₂ at its decarboxylation step and the pyomelanin route does not, so pyomelanin keeps slightly more carbon per tetramer.

## Structural checks on the transplanted tyrosinase

The GenBank annotation for the *Rhizobium etli* MelA tyrosinase (U80928, locus RHE_PD00076) gives a 609-residue protein, but a second in-frame start suggested 503. I predicted both with AlphaFold2 (ColabFold).

| | Full length (609 aa) | Trimmed (503 aa) |
|---|---|---|
| Mean pLDDT | 76.2 | **84.9** |
| CuA site | 86.1 | **89.9** |
| CuB site | 71.8 | **74.9** |

The trimmed version wins, and the extra N-terminal stretch in the long version scores below 30, which means AlphaFold finds no stable fold there. I used the trimmed sequence.

DynaMut2 on three residues in the flexible copper-binding loop:

| Mutation | ΔΔG (kcal/mol) |
|---|---|
| H441A | −0.2 |
| G443A | −0.3 |
| D444A | +0.5 |

Small, mixed-sign values are what a flexible loop looks like. They say nothing about copper binding or catalysis. DynaMut2 only scores fold stability.

## What this does not show

- No experimental validation. Every number is a stoichiometric upper bound, not a predicted titre.
- FBA ignores enzyme kinetics, expression, regulation and metabolic burden.
- Tyrosinase needs copper, which FBA cannot represent.
- The pyomelanin tetramer size (n = 4) is borrowed from eumelanin by analogy.
- Layer 2 kinetics use a surrogate organism.
- My attempt to build a *Thermosynechococcus elongatus* model from scratch failed (missing photosystem reactions and an incompatible compartment naming scheme blocked gap-filling), so I used iJN678 instead.

## Main sources

Nogales et al. 2012 (iJN678) · Kugler & Stensjö 2023 (autotrophic constraints) · Okuda et al. 2014 (eumelanin oligomer size) · Berlendis et al. 2010 · Xu et al. 2016 · Lieven et al. 2020 (MEMOTE) · Ebrahim et al. 2013 (COBRApy) · Mirdita et al. 2022 (ColabFold) · Rodrigues et al. 2021 (DynaMut2)

## Acknowledgements

Tools: COBRApy, MEMOTE, RDKit, ColabFold, DynaMut2, KEGG, BiGG, NCBI GenBank. I used an AI assistant (Claude) for coding help and for drafting and editing text. I ran and interpreted the analyses and am responsible for the content.

## Contact

Huria · BS Biotechnology, Begum Nusrat Bhutto Women University, Sukkur, Sindh, Pakistan · hashmihuriaraheel@gmail.com

