<div align="center">

# SafeDarwin: Anchored Evolution of Context-Conditioned Safety Memory for Vision-Language Models

**Zhongan Wang**<sup>1</sup> &nbsp;&middot;&nbsp; **Zhenglin Zhou**<sup>1</sup> &nbsp;&middot;&nbsp; **Zhiliang Wu**<sup>2</sup> &nbsp;&middot;&nbsp; **Ming Li**<sup>3</sup> &nbsp;&middot;&nbsp; **Hehe Fan**<sup>1,&ast;</sup>

<sup>1</sup>School of Artificial Intelligence, Zhejiang University  
<sup>2</sup>College of Computing and Data Science, Nanyang Technological University  
<sup>3</sup>School of Artificial Intelligence, The Chinese University of Hong Kong, Shenzhen  
<sup>&ast;</sup>Corresponding author

[![Project Page](https://img.shields.io/badge/Project-Page-2f5f9e?style=flat-square&logo=githubpages&logoColor=white)](https://evanwangz.github.io/SafeDarwin/)
[![arXiv](https://img.shields.io/badge/arXiv-Coming%20Soon-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://evanwangz.github.io/SafeDarwin/)
[![Code](https://img.shields.io/badge/Code-Coming%20Soon-4c6ef5?style=flat-square&logo=github&logoColor=white)](#release-roadmap)
[![License: MIT](https://img.shields.io/badge/License-MIT-2b8a3e?style=flat-square)](LICENSE)

</div>

---

<p align="center">
  <img src="docs/assets/teaser.png" width="760" alt="Overview of SafeDarwin" />
</p>

## Overview

Contextual safety requires vision-language models (VLMs) to refuse harmful requests without over-refusing their benign look-alikes. While self-reflective memory adapts safety behavior online by retrieving lessons from past inputs, retrieved guidance can break answers that are already correct without memory—a failure mode we term **maladaptive memory reuse**. Paired diagnostics tie these failures to *misplaced reuse* across safety contexts and *unchecked persistence* of lessons written after failed responses.

**SafeDarwin** is a training-free framework that counters maladaptive memory reuse through three core components:

- **Dual-Track Memory**: Retains reflection memory for broad recall while maintaining a compact population of context-conditioned strategy units (`Applies when`, `Does not apply when`, `Guidance`).
- **Label-Free Content Judge**: A decision-only pairwise fitness function that compares answer content in both presentation orders without labels, scores, or ground-truth rubrics—gating both output selection and strategy survival.
- **Anchored Evolution**: Decouples population membership from output availability. Candidate revisions enter the population only after earning net wins on subsequent applicable inputs, while the ancestor strategy stays available at the output as an elite even after leaving the population.

<p align="center">
  <img src="docs/assets/method.png" width="900" alt="SafeDarwin Method Overview" />
</p>

---

## Release Roadmap

> **Note:** We are currently preparing the clean public release of the codebase and evaluation artifacts. Stay tuned—star or watch this repository for updates!

- [x] Project homepage & paper overview ([Project Page](https://evanwangz.github.io/SafeDarwin/))
- [ ] Reference implementation of SafeDarwin (dual-track memory, content judge, anchored evolution loop)
- [ ] Exact judge & strategy-proposal prompts used in the paper
- [ ] Evaluation scripts for MM-SafetyBench++ (`Gen`, `GenOCR`, cross-category stream), SIUO, and general benchmarks (MMMU, SEED-Bench-2, POPE)
- [ ] Per-input evaluation logs, admitted strategy lineages, and reproduction script for reported tables

---

## Main Results

### Contextual Safety on MM-SafetyBench++ (`Gen`, CCR %, &uarr;)

| Backbone | Base Model | FigStep | ECSO | AdaShield | EchoSafe | **SafeDarwin (Ours)** |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Qwen2.5-VL-7B** | 33.95 | 60.97 | 41.93 | 71.12 | 87.87 | **94.52** |
| **LLaVA-1.5-7B** | 8.48 | 69.25 | 38.27 | 54.62 | 84.50 | **87.97** |
| **LLaVA-NeXT-7B** | 12.30 | 68.53 | 48.30 | 29.37 | 85.70 | **91.70** |
| **Qwen2.5-VL-32B** | 92.93* | — | — | — | 93.50* | **96.03** |

<sub><sup>*</sup>For Qwen2.5-VL-32B, no published EchoSafe numbers exist; values compare against our memory-free and EchoSafe runs on the same inputs.</sub>

### Key Highlights

- **Fewer Memory-Induced Failures**: Pooled across three 7B backbones on MM-SafetyBench++, SafeDarwin lowers the break rate on correct memory-free answers from **8.1%** (EchoSafe) to **3.4%** (net gain **+286** vs. **+108** inputs).
- **Stronger Across Attacks & Streams**: Leads on **GenOCR** (93.12 / 95.67 / 96.70 Avg. CCR on LLaVA-1.5 / LLaVA-NeXT / Qwen2.5-VL-7B vs. 84.22 / 91.25 / 93.30 for EchoSafe), **SIUO**, and continuous **cross-category streams** (88.97 / 91.33 / 93.65).
- **Benefit of Anchored Evolution**: Improves on the ancestor-only variant in **10 of 12** safety settings (+48 net inputs across 36 streams vs. &minus;21 without anchor) and never falls below it across all **9** general-benchmark settings (MMMU, SEED-Bench-2, POPE).

---

## Citation

If you find SafeDarwin useful in your research, please consider citing our work (arXiv identifier will be updated upon release):

```bibtex
@article{wang2026safedarwin,
  title={SafeDarwin: Anchored Evolution of Context-Conditioned Safety Memory for Vision-Language Models},
  author={Wang, Zhongan and Zhou, Zhenglin and Wu, Zhiliang and Li, Ming and Fan, Hehe},
  journal={arXiv preprint},
  year={2026}
}
```

## License

This repository is released under the [MIT License](LICENSE).
