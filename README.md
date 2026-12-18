# In-Context Learning as a Rehearsal of Recovery for Depth Pruning

[![arXiv](https://img.shields.io/badge/arXiv-2612.29360-b31b1b.svg)](https://arxiv.org/abs/2612.29360)
[![Project Page](https://img.shields.io/badge/Project-Page-03C75A.svg)](https://naver-ai.github.io/ICL4DepthPruning/)
[![ICLR 2027](https://img.shields.io/badge/ICLR-2027-1F3F7A.svg)](https://arxiv.org/abs/2612.29360)

[Geewook Kim](https://geewook.kim/) and [Sangdoo Yun](https://sangdooyun.github.io/)

NAVER CLOUD AI, NAVER AI Lab

Depth pruning removes whole transformer layers and then repairs the model by fine-tuning, but which layers can go is known only after the repair. We rehearse the repair instead: we remove one layer and see if in-context learning (ICL) still works, which needs forward passes only, about 3% of a prune-and-repair run. At 25% removal, our method has the best five-model average under both repair objectives.

Details are on the [project page](https://naver-ai.github.io/ICL4DepthPruning/).

<p align="center">
  <a href="https://naver-ai.github.io/ICL4DepthPruning/"><img src="docs/assets/explainer.gif" width="480" alt="A one-minute explanation of the paper" /></a>
</p>

<p align="center">
  <img src="docs/assets/teaser.png" width="100%" alt="Which layers can go, rehearse it with in-context learning, near the best after repair" />
</p>

## Code

We intend to release our code, including the selection method and the probe suite, after our institution's code-release review.

## Citation

```bibtex
@inproceedings{kim2027icl,
  title     = {In-Context Learning as a Rehearsal of Recovery for Depth Pruning},
  author    = {Kim, Geewook and Yun, Sangdoo},
  booktitle = {International Conference on Learning Representations (ICLR)},
  year      = {2027},
  eprint    = {2612.29360},
  archivePrefix = {arXiv},
  url       = {https://arxiv.org/abs/2612.29360}
}
```
