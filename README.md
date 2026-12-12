# SkimPrefill

### Let a Small Model Read First: Faster Prefill for Long Interleaved Image-Text Inputs

[![arXiv](https://img.shields.io/badge/arXiv-2611.24431-b31b1b.svg)](https://arxiv.org/abs/2611.24431)
[![Project page](https://img.shields.io/badge/Project-page-2f6fe4.svg)](https://tuda-hwai.github.io/projects/SkimPrefill/)

Xiaolin Lin<sup>1</sup>, Kai-Chiang Wu<sup>2</sup>, Bing Li<sup>3</sup>, Grace Li Zhang<sup>1</sup>

<sup>1</sup>Technische Universität Darmstadt, <sup>2</sup>National Yang Ming Chiao Tung University, <sup>3</sup>TU Ilmenau

> **Code coming soon.** We will release the code in this repository once the paper is accepted.

![Figure 2 of the paper](assets/teaser.png)

On long documents and image collections, a vision-language model spends most of the wait for its first token on the prefill. **SkimPrefill** lets a small hybrid model read the input first, ranks every image and paragraph with one of its attention heads, and gives the target only the top units, as an ordinary, shorter prompt.

More results and an animated walk-through of the method are on the [project page](https://tuda-hwai.github.io/projects/SkimPrefill/).

## Citation

```bibtex
@misc{lin2026skimprefill,
  title         = {Let a Small Model Read First: Faster Prefill for Long
                   Interleaved Image-Text Inputs},
  author        = {Lin, Xiaolin and Wu, Kai-Chiang and Li, Bing and Zhang, Grace Li},
  year          = {2026},
  eprint        = {2611.24431},
  archivePrefix = {arXiv},
  primaryClass  = {cs.CV},
  url           = {https://arxiv.org/abs/2611.24431}
}
```
