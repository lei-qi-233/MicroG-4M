<div align="center">
  <h1>MicroG-4M: A Benchmark Dataset Specific for HAR, VQA, and Captioning under Microgravity</h1>
  <h3>Go Beyond Earth: Understanding Human Actions and Scenes in Microgravity Environments</h3>

<div>
    <a href='https://scholar.google.com/citations?user=aqGMqEcAAAAJ' target='_blank'>Di Wen</a><sup>*</sup>&emsp;
    <a href='https://scholar.google.com/citations?user=TR4XTmAAAAAJ' target='_blank'>Lei Qi</a><sup>*</sup>&emsp;
    <a href='https://scholar.google.com/citations?user=pA9c0YsAAAAJ' target='_blank'>Kunyu Peng</a><sup>&#8224;</sup>&emsp;
    <a href='https://yangkailun.com/' target='_blank'>Kailun Yang</a>&emsp;
    <a href='https://scholar.google.com/citations?user=9A9B_u0AAAAJ' target='_blank'>Fei Teng</a>&emsp;
    <a href='https://scholar.google.com/citations?user=B0Us5zcAAAAJ' target='_blank'>Ao Luo</a><br>
    <a href='https://scholar.google.com/citations?user=vK6jKMoAAAAJ' target='_blank'>Jia Fu</a>&emsp;
    <a href='https://scholar.google.com/citations?user=nG2ebe8AAAAJ' target='_blank'>Yufan Chen</a>&emsp;
    <a href='https://scholar.google.com/citations?user=tJYUHDgAAAAJ' target='_blank'>Ruiping Liu</a>&emsp;
    <a href='https://scholar.google.com/citations?user=DqU2TTEAAAAJ' target='_blank'>Yitian Shi</a>&emsp;
    <a href='https://scholar.google.com/citations?user=4YLsmYIAAAAJ' target='_blank'>M. Saquib Sarfraz</a>&emsp;
    <a href='https://scholar.google.com/citations?user=SFCOJxMAAAAJ' target='_blank'>Rainer Stiefelhagen</a>
  </div>

  <br>
  <strong>Accepted to <a href='https://iclr.cc/virtual/2026/poster/10008098' target='_blank'>ICLR 2026</a></strong> 🎉<br>
  <sub><sup>*</sup> Equal contribution &emsp; <sup>&#8224;</sup> Corresponding author</sub><br>
  <br>

![](./assets/main_teaser.jpg)
</div>

---

### 🚀 Quick Links

<p align="center">
  <a href="https://arxiv.org/abs/2506.02845">
    <img src="https://img.shields.io/badge/arXiv-Paper-b31b1b?logo=arxiv" alt="arXiv Paper"/>
  </a>
  <a href="https://huggingface.co/datasets/LEI-QI-233/MicroG-4M">
    <img src="https://img.shields.io/badge/Hugging%20Face-Dataset-orange?logo=huggingface" alt="Hugging Face Dataset"/>
  </a>
  <a href="https://huggingface.co/lei-qi-233/MicroG-4M-models">
    <img src="https://img.shields.io/badge/Hugging%20Face-Models-yellow?logo=huggingface" alt="Hugging Face Models"/>
  </a>
  <a href="./code/CODE.md">
    <img src="https://img.shields.io/badge/GitHub-CODE.md-28C840?logo=github" alt="CODE.md"/>
  </a>
  <a href="./benchmark/BENCHMARK.md">
    <img src="https://img.shields.io/badge/GitHub-BENCHMARK.md-1E90FF?logo=github" alt="BENCHMARK.md"/>
  </a>
  <a href="./statistics/STATISTICS.md">
    <img src="https://img.shields.io/badge/GitHub-STATISTICS.md-violet?logo=github" alt="STATISTICS.md"/>
  </a>
</p>

---

### 📢 Updates

**2026-10-28:** We added [`VIDEO_MAPPING.md`](https://huggingface.co/datasets/lei-qi-233/MicroG-4M/blob/main/videos/VIDEO_MAPPING.md) to the `videos` folder of our Hugging Face repository. From now on, the new videos for all unavailable source videos and how to process them will be updated there. This includes the new videos for `G8gZRWJ4jSo`.

<details>
<summary>Earlier updates</summary>

**2026-10-28 (superseded by the update above):** A temporary workaround is now available for the unavailable source video `G8gZRWJ4jSo`: the same video is still hosted on the publisher's official website, and we have verified that it corresponds frame by frame to the three affected clips. See [Issue #1](https://github.com/lei-qi-233/MicroG-4M/issues/1) for the source and the exact frame correspondence. We are still working on a permanent solution and will post further updates there.

**2026-10-27:** One source video used in MicroG-4M (YouTube ID: `G8gZRWJ4jSo`) has been reported as unavailable, affecting three annotated clips. We have contacted its potential publishers to clarify permissions for continued use and redistribution of these clips. We will update [Issue #1](https://github.com/lei-qi-233/MicroG-4M/issues/1) as soon as more information becomes available.

</details>

---

## Introduction

Despite substantial progress in terrestrial video understanding, most existing datasets remain limited to Earth’s gravity. Microgravity alters human motion, interactions, and visual semantics—walking resembles swimming, objects float unpredictably, and activities occur within confined spacecraft interiors—revealing a critical gap for domain-robust vision systems in safety-critical space applications.  

To address this, we introduce **MicroG-4M**, the first large-scale dataset and benchmark for spatio-temporal and semantic understanding of human activities in microgravity. MicroG-4M includes:
- **4,759** three-second video clips from real missions (ISS, Tiangong, EVA) and curated cinematic simulations
- **50** action categories capturing microgravity-specific motions and interactions
- **390,000+** annotations with bounding boxes
- **13,000+** multi-label action annotations
- **1,238** human-written, context-rich captions
- **7,000+** open-ended question–answer pairs supporting factual, causal, and counterfactual reasoning


MicroG-4M supports three core tasks:
1. **Fine-grained multi-label action recognition**  
2. **Video captioning**  
3. **Video question answering (VQA)**  

Baseline evaluations using state-of-the-art models (e.g., SlowFast, X3D, InternVideo, GPT-4o) demonstrate significant performance degradation under microgravity, underlining the necessity of dedicated benchmarks and domain-specific adaptation.


## Four Core Characteristics (“4M”)
- **Multi-domain**: videos from real missions (ISS, Tiangong, EVA) and cinematic simulations
- **Multimodal**: videos with bounding boxes, captions, and QA annotations
- **Multi-task**: supports action recognition, captioning, and VQA
- **Microgravity**: captures space-related motion and interactions  

## Annotation Process

- **Action labels:** assigned entirely by human annotators.
- **Bounding boxes:** generated by our automated annotation pipeline and reviewed by human annotators.
- **Captions:** written by human annotators based on frame-by-frame inspection and checked against official space agency resources, such as crew rosters and mission reports. Large language models were used only to polish the language.
- **Question–answer pairs:** candidates were proposed by a large language model, then filtered, verified, and finalized by human annotators.
- **Quality control:** a team of 9 annotators cross-verified the annotations, reviewing action labels together with their bounding boxes, and resolved disagreements through group discussion.

---

## Getting Started

1. Download the annotations from [Hugging Face](https://huggingface.co/datasets/lei-qi-233/MicroG-4M).
2. Obtain and process the source videos as described in the [dataset README](https://huggingface.co/datasets/lei-qi-233/MicroG-4M/blob/main/README.md).
3. Train or evaluate models with the code described in [CODE.md](./code/CODE.md), or start from our [fine-tuned models](https://huggingface.co/lei-qi-233/MicroG-4M-models).

## Resources

| Resource | Description |
|---|---|
| [Dataset](https://huggingface.co/datasets/lei-qi-233/MicroG-4M) | Annotations, label maps, and QA/caption files (source videos not included) |
| [Models](https://huggingface.co/lei-qi-233/MicroG-4M-models) | Fine-tuned action recognition models and detailed output data |
| [Code](./code/CODE.md) | Dataset creation, format conversion, training, and evaluation |
| [Benchmark](./benchmark/BENCHMARK.md) | Results of all baseline models and evaluation details |
| [Statistics](./statistics/STATISTICS.md) | Dataset and benchmark statistics, with summaries for [the dataset](./statistics/dataset_statistics/HAR_Dataset_Statistics.pdf) and [fine-tuning](./statistics/benchmark_statistics/HAR_finetune_eval.pdf) |

---

## License

The code in this repository is released under the [MIT License](./LICENSE). The annotations on Hugging Face are released under CC BY 4.0. These licenses do not cover the source videos, which remain the property of their respective owners.

## Contributors
The MicroG-4M benchmark dataset and this GitHub repository are established and maintained by:

* **[Lei Qi](https://github.com/LEI-QI-233)**<sup>*</sup>: Dataset construction, HAR annotation & benchmarking.
* **[Di Wen](https://github.com/Kratos-Wen)**<sup>*</sup>: VQA & Captioning annotation & benchmarking.
* **[Kunyu Peng](https://cvhci.iar.kit.edu/people_2123.php)**: Research supervision.

<sup>*</sup> **Equal contribution (Co-first authors).**


## Use of AI Tools
The code for MicroG-4M was written and the models were trained mainly by hand, with AI tools used only as assistants. Large language models were also used to polish captions and propose candidate question–answer pairs, as described in the paper.

Starting from 2026-10-28, much of the dataset maintenance, such as finding alternative videos for unavailable sources and verifying their frame correspondence, is carried out by AI tools and reviewed by the authors.

## Citing MicroG-4M

If you find this dataset useful in your research, please use the following BibTeX entry for citation:

```bibtex
@inproceedings{ICLR2026_16d01d8b,
 author = {Wen, Di and Qi, Lei and Peng, Kunyu and Yang, Kailun and Teng, Fei and Luo, Ao and Fu, Jia and Chen, Yufan and Liu, Ruiping and Shi, Yitian and Sarfraz, M. and Stiefelhagen, Rainer},
 booktitle = {International Conference on Learning Representations},
 editor = {C. Vondrick and B. Hariharan and C. Raffel and L. Pinto and D. Yang and A. Faust},
 pages = {13433--13468},
 title = {Go Beyond Earth: Understanding Human Actions and Scenes in Microgravity Environments},
 url = {https://proceedings.iclr.cc/paper_files/paper/2026/file/16d01d8b6e017d7c4319857d604a95a8-Paper-Conference.pdf},
 volume = {2026},
 year = {2026}
}
```

## Reference
Our action-recognition baselines are based on code from [PySlowFast](https://github.com/facebookresearch/SlowFast)

```BibTeX
@misc{fan2020pyslowfast,
  author =       {Haoqi Fan and Yanghao Li and Bo Xiong and Wan-Yen Lo and
                  Christoph Feichtenhofer},
  title =        {PySlowFast},
  howpublished = {\url{https://github.com/facebookresearch/slowfast}},
  year =         {2020}
}
```

