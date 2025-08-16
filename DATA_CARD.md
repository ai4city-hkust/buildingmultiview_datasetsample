# DATA CARD (Sample)

## What is this?
A small, publishable subset of the training data for transparency & reproducibility.

## Structure
- data/<task>/
  - images/: raw images (subset)
  - labels.csv: ground-truth labels for this subset
- TRAIN_EXAMPLES.jsonl: a few supervision examples per task
- PROMPTS.md: verbatim prompts extracted from the code
- LICENSE.txt: license and usage restriction (fill in)

## Label schema
- Single-label tasks: architecturetype, exteriortype, floorcount, propertyType, green, swimmingpool, wwr, rooftype
  - CSV columns: Filename, Label
- Multi-label task: landuse
  - CSV columns: Filename, Labels (e.g., "3;4;6")
- Multi-attribute tasks:
  - road: Filename, RCR, FD
  - footprint: Filename, BD, LB, BDP

## Preprocess
Describe crop/resize, color space, filtering, augmentation (if any).

## Provenance & License
Describe data source(s), collection period, geographic scope, and license terms.
