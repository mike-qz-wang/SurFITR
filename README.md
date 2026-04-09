<p align="center">
  <img src="assets/logo.png" alt="SurFITR Logo" width="200">
</p>

<h1 align="center"><b>Sur</b>veillance <b>F</b>orgery <b>I</b>mage <b>T</b>est <b>R</b>ange</h1>
<h2 align="center">SurFITR: A Dataset for Surveillance Image Forgery Detection and Localisation</h2>

<p align="center">
  <a href="https://arxiv.org/abs/2604.07101">Paper</a> |
  <a href="https://huggingface.co/datasets/wqz995/SurFITR">🤗 HuggingFace Dataset</a> |
  <a href="#">Appendix</a>
</p>

---

<p align="center">
  <img src="assets/teaser.png" alt="SurFITR Teaser" width="800">
</p>

## Abstract

We present the **Sur**veillance **F**orgery **I**mage **T**est **R**ange (SurFITR), a dataset for surveillance-style image forgery detection and localisation, in response to recent advances in open-access image generation models that raise concerns about falsifying visual evidence. Existing forgery models, trained on datasets with full-image synthesis or large manipulated regions in object-centric images, struggle to generalise to surveillance scenarios. This is because tampering in surveillance imagery is typically localised and subtle, occurring in scenes with varied viewpoints, small or occluded subjects, and lower visual quality. To address this gap, SurFITR provides a large collection of forensically valuable imagery generated via a multimodal LLM-powered pipeline, enabling semantically aware, fine-grained editing across diverse surveillance scenes. It contains over 137k tampered images with varying resolutions and edit types, generated using multiple image editing models. Extensive experiments show that existing detectors degrade significantly on SurFITR, while training on SurFITR yields substantial improvements in both in-domain and cross-domain performance.

## License

This dataset will be released under the [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) license.
