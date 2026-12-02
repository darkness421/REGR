# REGR

**Reciprocal Evidence-Graph Refinement for Aerial Multi-Object Tracking**

[![Preprint](https://img.shields.io/badge/SSRN-Preprint-0066CC)](https://doi.org/10.2139/ssrn.7506854) ![Status](https://img.shields.io/badge/Status-Under%20Review-E6A23C) [![Code](https://img.shields.io/badge/Code-GitHub-24292f)](https://github.com/darkness421/Multi-drone-small-object-detection-with-3d-generation/tree/regr-public-release)

**Jong-Chan Park, So-Hee Lim, Sujin Park, Sang-Min Choi, and Gun-Woo Kim**

SSRN preprint posted September 22, 2026. Journal manuscript under review.

[Paper / DOI](https://doi.org/10.2139/ssrn.7506854) · [SSRN abstract](https://ssrn.com/abstract=7506854) · [Research implementation](https://github.com/darkness421/Multi-drone-small-object-detection-with-3d-generation/tree/regr-public-release)

## Overview

REGR is a deterministic, training-free post-processing approach for aerial multi-object tracking. It reconnects compatible tracklets using reciprocal evidence-based associations, conditional motion reliability, and frame-overlap constraints while preserving the upstream tracker observations.

## Evaluation

The preprint evaluates ByteTrack, OC-SORT, and Deep OC-SORT on all 50 MMOT test sequences. It reports mean IDF1 improvements of 2.51–4.43 percentage points with oracle boxes and 1.07–2.80 points with shared detector inputs. Additional experiments on M3OT assess conditional motion filtering.

## Code

The canonical implementation, fixed configurations, tests, and synthetic example are available in the [regr-public-release branch](https://github.com/darkness421/Multi-drone-small-object-detection-with-3d-generation/tree/regr-public-release).

```bash
git clone --branch regr-public-release --single-branch https://github.com/darkness421/Multi-drone-small-object-detection-with-3d-generation.git REGR-code
cd REGR-code
python -m pip install -e .
```

Follow the release branch README for usage and testing. This project page links to the existing implementation rather than duplicating it. The release documentation notes that a project-level redistribution license has not yet been selected.

## Citation

```bibtex
@misc{park2026regr,
  title  = {{REGR}: Reciprocal Evidence-Graph Refinement for Aerial Multi-Object Tracking},
  author = {Park, Jong-Chan and Lim, So-Hee and Park, Sujin and Choi, Sang-Min and Kim, Gun-Woo},
  year   = {2026},
  doi    = {10.2139/ssrn.7506854},
  note   = {SSRN preprint}
}
```
