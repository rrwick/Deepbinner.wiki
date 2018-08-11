
## Prerequisites

* Read sets (more is better):
  * Required: Barcoded read sets made with the [EXP-NBD103 native barcoding expansion](https://store.nanoporetech.com/native-barcoding-kit-1d.html).
  * Optional: Non-barcoded read sets made with the [SQK-LSK108 ligation sequencing kit 1D](https://store.nanoporetech.com/ligation-sequencing-kit-1d.html).
* Decent reference genomes for each of your samples. They don't have to be perfect – Nanopore-only assemblies should be fine.


## Steps

1. Basecall with Albacore
2. Create training samples with `deepbinner prep`
3. Balance and finalise the training data
