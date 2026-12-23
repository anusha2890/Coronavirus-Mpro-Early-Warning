# Coronavirus Early-Warning Prototype

**An unknown-virus flag plus a Drug-Spot Score for the SARS-CoV-2 main protease (Mpro).**

A small, free, beginner-friendly bioinformatics prototype. It runs in Google Colab, uses only public NCBI data, and needs no paid software.

> Status: early learning/research prototype. Not a medical or clinical tool.

## The idea

Most tools tell you *which known virus* a sequence belongs to. This project asks two extra questions:

1. **Is this sequence far from every virus I know?** If yes, flag it as possibly new.
2. **Even if it looks familiar, did the spots where the drug nirmatrelvir (Paxlovid) binds change?** If yes, the drug may fit worse.

The second question matters because a virus can look 99% the same as a known one while its drug-binding region has quietly changed.

## What it does

1. Downloads the Mpro protein of 7 coronaviruses (SARS-CoV-2, SARS-CoV, MERS-CoV, 229E, OC43, NL63, HKU1) from NCBI.
2. Converts each protein into a 3-mer "fingerprint" and draws a similarity map.
3. Flags sequences that are farther than normal from all known viruses.
4. Scores 19 drug-binding positions against a SARS-CoV-2 reference: GREEN, YELLOW or RED.
5. Checks drift of the drug spot in random real SARS-CoV-2 sequences from 2020 to 2026.

## How to run

1. Open `coronavirus_mpro_early_warning.ipynb` in Google Colab (upload it, or open it from GitHub).
2. Change the email in the first code cell to your own (NCBI asks for it).
3. Choose **Runtime -> Run all**. The drift step takes 5 to 10 minutes. Set `RUN_DRIFT = False` to skip it.

Requires: Python 3, Biopython, NumPy, scikit-learn, Matplotlib (all included or installed automatically in Colab).

## Results from our runs

| Check | Result |
|---|---|
| Similarity map | The 7 viruses separate, and relatives sit together (SARS-CoV next to SARS-CoV-2) |
| Unknown-virus flag | Distant viruses flagged clearly; close relatives of known viruses are hard to separate |
| Drug-Spot Score | SARS-CoV-2 and SARS-CoV GREEN; MERS-CoV, 229E, OC43, NL63, HKU1 RED |
| Familiar-looking virus with 4 changed drug-spot positions | Novelty check says "known", Drug-Spot Score says RED |
| Drift 2020 to 2026 (about 1,400 random real SARS-CoV-2 sequences) | Drug spot almost unchanged; 1 sequence with T190I, a previously reported variant |

### A lesson learned while building

An early drift graph showed a steady rise in drug-spot changes. It was an artifact: the short Mpro entries on NCBI include many **lab-made 3D structures** (PDB) with mutations added on purpose (for example C145A). Switching to entries from real virus samples (long ORF1ab polyproteins) removed the effect. Always check where your data comes from.

## Limits

- About 1,400 sequences out of millions, so rare changes can be missed.
- The sample is not perfectly random (first ~9,000 NCBI results per year).
- One changed sequence could be a sequencing error.
- RED means "the drug spot looks different", not "the drug fails". That needs docking or lab tests.
- The year is when a sequence was uploaded to NCBI, not when the virus was collected.
- The 19 drug-spot positions come from the literature below and should be checked against the 3D structure (PDB 7SI9).

## Possible next steps

- Dock nirmatrelvir to a changed Mpro (for example T190I) with AutoDock Vina.
- Weight known resistance hot spots (S144, M165, E166, H172, Q192) more heavily.
- Extend to other viruses and drug targets.

## References

- Hot spots for nirmatrelvir resistance in Mpro (bioRxiv, 2022): https://www.biorxiv.org/content/10.1101/2022.06.28.497978v1
- Published version of the same work: https://pmc.ncbi.nlm.nih.gov/articles/PMC10451032
- Naturally occurring Mpro polymorphisms near the drug site: https://pmc.ncbi.nlm.nih.gov/articles/PMC9916189
- Mpro substrate-binding residues, ScienceAsia 49 (2023): https://www.scienceasia.org/2023.49.n4/scias49_477.pdf
- Data: NCBI Protein database.

## Author

Anusha, B.Tech Biotechnology. Built as a self-directed learning project in computational biology.
