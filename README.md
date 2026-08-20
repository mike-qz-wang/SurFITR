<p align="center">
  <img src="assets/logo.png" alt="SurFITR Logo" width="200">
</p>

<h1 align="center"><b>Sur</b>veillance <b>F</b>orgery <b>I</b>mage <b>T</b>est <b>R</b>ange</h1>
<h2 align="center">SurFITR: A Dataset for Surveillance Image Forgery Detection and Localisation</h2>

<p align="center">
  <a href="https://arxiv.org/abs/2604.07101"><img src="https://img.shields.io/badge/arXiv-2604.07101-b31b1b.svg" alt="arXiv"></a>
  <img src="https://img.shields.io/badge/ACM%20MM-2026-0085CA.svg" alt="ACM MM 2026">
  <a href="https://huggingface.co/datasets/wqz995/SurFITR"><img src="https://img.shields.io/badge/%F0%9F%A4%97%20HuggingFace-Dataset-yellow.svg" alt="HuggingFace"></a>
  <a href="https://drive.google.com/file/d/1OaYEI_iWdoCq9JH3tY52qxV9P1Tu7Pvo/view?usp=sharing"><img src="https://img.shields.io/badge/Appendix-grey.svg" alt="Appendix"></a>
</p>

---

<p align="center">
  <img src="assets/teaser.png" alt="SurFITR Teaser" width="800">
</p>

## Abstract

We present the **Sur**veillance **F**orgery **I**mage **T**est **R**ange (SurFITR), a dataset for surveillance-style image forgery detection and localisation, in response to recent advances in open-access image generation models that raise concerns about falsifying visual evidence. Existing forgery models, trained on datasets with full-image synthesis or large manipulated regions in object-centric images, struggle to generalise to surveillance scenarios. This is because tampering in surveillance imagery is typically localised and subtle, occurring in scenes with varied viewpoints, small or occluded subjects, and lower visual quality. To address this gap, SurFITR provides a large collection of forensically valuable imagery generated via a multimodal LLM-powered pipeline, enabling semantically aware, fine-grained editing across diverse surveillance scenes. It contains over 137k tampered images with varying resolutions and edit types, generated using multiple image editing models. Extensive experiments show that existing detectors degrade significantly on SurFITR, while training on SurFITR yields substantial improvements in both in-domain and cross-domain performance.

## Updates

- **Dataset release:** SurFITR will be publicly released before appearing at the conference.
- **Accepted at ACM Multimedia 2026 (ACM MM '26).**

## License

This dataset will be released under the [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) license.

## Citation

If you find our work useful, please cite:

```bibtex
@article{wang2026surfitr,
  title={SurFITR: A Dataset for Surveillance Image Forgery Detection and Localisation},
  author={Wang, Qizhou and Pang, Guansong and Leckie, Christopher},
  journal={arXiv preprint arXiv:2604.07101},
  year={2026}
}
```
