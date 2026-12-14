<h1 align="center">DiCa</h1>
<p align="center"><strong>Displacement-Guided Caching for Multimodal Flow Editing</strong></p>

<p align="center">
  <a href="https://cnsdqd-dyb.github.io/">Yubo Dong</a><sup>1</sup> &nbsp; Xu Jingran<sup>2</sup> &nbsp; Liang Zhang<sup>2</sup> &nbsp; Linjian Mo<sup>2</sup> &nbsp; <a href="https://hehefan.github.io/">Hehe Fan</a><sup>1</sup><br>
  <sup>1</sup> Zhejiang University &nbsp; · &nbsp; <sup>2</sup> Ant Group
</p>

<p align="center">
  <a href="https://cnsdqd-dyb.github.io/workshare/dica/DiCa.pdf"><strong>Paper (PDF)</strong></a> &nbsp; · &nbsp;
  <a href="https://cnsdqd-dyb.github.io/workshare/dica/">Project page</a> &nbsp; · &nbsp;
  <a href="https://cnsdqd-dyb.github.io/workshare/dica/#video">Watch video</a> &nbsp; · &nbsp;
  <a href="https://cnsdqd-dyb.github.io/workshare/dica/#examples">Compare edits</a> &nbsp; · &nbsp;
  <a href="#citation">BibTeX</a>
</p>

When you ask a model to add glasses to a rabbit, which parts of the image should it recompute? **DiCa** uses changes in the editing state to choose where to spend a limited token budget. The same rule works for images, videos and native 3D assets without additional training.

[![Figure 1. Token selection for the rabbit's glasses and comparisons of cached, DiCa and uncached editing for images, video and 3D.](assets/teaser.webp)](https://cnsdqd-dyb.github.io/workshare/dica/#examples)

> **Code release** · We are preparing the implementation for public release. This repository currently contains the paper figures and citation information. Follow the repository for updates.

## Editing quality at a fixed compute budget

On FiVE-Bench, adding DiCa to RAS reduces latent error by **82.7%** while maintaining the same **3.87×** speedup over uncached video editing.

| Task | Speedup vs. uncached | RAS MSE ↓ | RAS + DiCa MSE ↓ | Reduction |
|:---|---:|---:|---:|---:|
| Image · PIE-Bench | 1.92× | 0.29901 | **0.14471** | 51.6% |
| Video · FiVE-Bench | 3.87× | 0.02699 | **0.00468** | 82.7% |
| Native 3D · Eval3DEdit | 4.37× | 1.83238 | **0.72113** | 60.6% |

[Table 2 in the paper](https://cnsdqd-dyb.github.io/workshare/dica/DiCa.pdf#page=7) reports the same rounded speedup for both methods in each row. Latency excludes encoding and decoding. MSE measures the difference from the uncached output. The reduction compares RAS + DiCa with RAS alone.

[Watch the results](https://cnsdqd-dyb.github.io/workshare/dica/overview.mp4#t=147) · [Side-by-side comparisons](https://cnsdqd-dyb.github.io/workshare/dica/overview.mp4#t=175)

## How DiCa chooses tokens

![The source and target branches use separate caches and share a mask selected by displacement from the last full refresh.](assets/method.png)

1. **Save an anchor.** At each full refresh, store the current editing state before the integration step.
2. **Rank the changes.** At a partial refresh, measure each token’s displacement from that anchor and select the top *K* tokens within the existing budget.
3. **Refresh both branches.** Recompute the same positions in the source and target branches. Each branch keeps its own feature cache.

DiCa keeps the host’s refresh schedule and requires no attention maps. The paper evaluates it with ToCa, DuCa, RAS and an adaptation of BiGain.

[Watch token selection](https://cnsdqd-dyb.github.io/workshare/dica/overview.mp4#t=106) · [Read the algorithm](https://cnsdqd-dyb.github.io/workshare/dica/DiCa.pdf#page=12)

## Citation

```bibtex
@misc{dong2026dica,
  title  = {{DiCa}: Displacement-Guided Caching for Multimodal Flow Editing},
  author = {Yubo Dong and Xu Jingran and Liang Zhang and Linjian Mo and Hehe Fan},
  year   = {2026},
  url    = {https://cnsdqd-dyb.github.io/workshare/dica/}
}
```
