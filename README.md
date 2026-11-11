<p align="center">
  <img src="assets/logo.png" alt="SurFITR Logo" width="200">
</p>

<h1 align="center"><b>Sur</b>veillance <b>F</b>orgery <b>I</b>mage <b>T</b>est <b>R</b>ange</h1>
<h2 align="center">SurFITR: A Dataset for Surveillance Image Forgery Detection and Localisation</h2>

<p align="center">
  <a href="https://arxiv.org/abs/2604.07101"><img src="https://img.shields.io/badge/arXiv-2604.07101-b31b1b.svg" alt="arXiv"></a>
  <a href="https://doi.org/10.1145/3767308.3838668"><img src="https://img.shields.io/badge/ACM%20MM%20%2726-10.1145%2F3767308.3838668-0085CA.svg" alt="ACM MM 2026"></a>
  <a href="https://huggingface.co/datasets/wqz995/SurFITR-Detection"><img src="https://img.shields.io/badge/%F0%9F%A4%97%20HuggingFace-Detection-yellow.svg" alt="SurFITR-Detection on HuggingFace"></a>
  <a href="https://huggingface.co/datasets/wqz995/SurFITR-Localisation"><img src="https://img.shields.io/badge/%F0%9F%A4%97%20HuggingFace-Localisation%20(gated)-orange.svg" alt="SurFITR-Localisation on HuggingFace"></a>
  <a href="https://drive.google.com/file/d/1OaYEI_iWdoCq9JH3tY52qxV9P1Tu7Pvo/view?usp=sharing"><img src="https://img.shields.io/badge/Appendix-grey.svg" alt="Appendix"></a>
</p>

---

<p align="center">
  <img src="assets/teaser.png" alt="SurFITR Teaser" width="800">
</p>

## Abstract

We present the **Sur**veillance **F**orgery **I**mage **T**est **R**ange (SurFITR), a dataset for surveillance-style image forgery detection and localisation, in response to recent advances in open-access image generation models that raise concerns about falsifying visual evidence. Existing forgery models, trained on datasets with full-image synthesis or large manipulated regions in object-centric images, struggle to generalise to surveillance scenarios. This is because tampering in surveillance imagery is typically localised and subtle, occurring in scenes with varied viewpoints, small or occluded subjects, and lower visual quality. To address this gap, SurFITR provides a large collection of forensically valuable imagery generated via a multimodal LLM-powered pipeline, enabling semantically aware, fine-grained editing across diverse surveillance scenes. It contains over 137k tampered images with varying resolutions and edit types, generated using multiple image editing models. Extensive experiments show that existing detectors degrade significantly on SurFITR, while training on SurFITR yields substantial improvements in both in-domain and cross-domain performance.

## Updates

- **November 2026 — Dataset released.** SurFITR is now available on Hugging Face in two parts: [SurFITR-Detection](https://huggingface.co/datasets/wqz995/SurFITR-Detection) (open) and [SurFITR-Localisation](https://huggingface.co/datasets/wqz995/SurFITR-Localisation) (gated).
- **Accepted at ACM Multimedia 2026 (ACM MM '26)** — [paper in the ACM Digital Library](https://doi.org/10.1145/3767308.3838668).

## Dataset

SurFITR is released as two Hugging Face repositories:

| Repository | Contents | Access |
|---|---|---|
| [SurFITR-Detection](https://huggingface.co/datasets/wqz995/SurFITR-Detection) | Real and tampered images with image-level labels and metadata | Open, no request needed |
| [SurFITR-Localisation](https://huggingface.co/datasets/wqz995/SurFITR-Localisation) | Pixel-level tampering masks for every tampered image | Gated, request access on the dataset page |

The previous address, `wqz995/SurFITR`, now points to SurFITR-Detection.

### Collections and splits

| Collection | Editing models | Split | Real | Tampered |
|---|---|---|---:|---:|
| **SurFITR-Base** | FLUX.1-Fill-dev | `train` | 52,752 | 52,752 |
| | | `test` | 55,419 | 55,419 |
| **SurFITR-Transfer** | FLUX.2 klein, Z-Image, Qwen-Image-Edit, Stable Diffusion 3.5 | `train` (Eval 1) | 14,963 | 14,963 |
| | | `test` (Eval 2) | 15,022 | 15,022 |

Images are drawn from six surveillance corpora: UCF Crime, NTU Fight, ShanghaiTech, CUHK Avenue, UCSD Ped1 and UCSD Ped2. Each tampered image has one of four edit types: addition (`addition`), removal (`removal`), targeted replacement (`re_t`) and open-ended replacement (`re_o`).

### Download

```bash
pip install -U huggingface_hub

# Detection (open)
hf download wqz995/SurFITR-Detection --repo-type dataset --local-dir SurFITR
mkdir -p SurFITR/base SurFITR/transfer
tar -xzf SurFITR/base.tar.gz -C SurFITR/base
tar -xzf SurFITR/transfer.tar.gz -C SurFITR/transfer

# Localisation masks (gated: request access on the dataset page, then log in)
hf auth login
hf download wqz995/SurFITR-Localisation --repo-type dataset --local-dir SurFITR
tar -xzf SurFITR/base_masks.tar.gz -C SurFITR/base
tar -xzf SurFITR/transfer_masks.tar.gz -C SurFITR/transfer
```

### Structure

Extracting the mask archives over the detection folders places each mask next to its image:

```
SurFITR/
├── base/
│   ├── metadata.csv
│   ├── real/{1_ucf,2_ntu,3_shanghai,4_cuhk,5_ucsd_1,6_ucsd_2}/{train,test}/00000001.jpg
│   └── fake/{1_ucf,2_ntu,3_shanghai,4_cuhk,5_ucsd_1,6_ucsd_2}/{train,test}/
│       ├── 00000001.jpg         # tampered image (SurFITR-Detection)
│       └── 00000001_mask.jpg    # tampering mask (SurFITR-Localisation)
└── transfer/                    # same layout
```

- `metadata.csv` has one row per image with the columns `filename`, `split`, `source_dataset`, `label` (`real` or `fake`) and `editing_type`; the Transfer collection adds `model`.
- Masks have the same resolution as their image; white pixels mark the tampered region. Real images have no mask.

## License

SurFITR is released under the [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) license, for research use only.

## Citation

If you find SurFITR useful for your research, please cite our paper.

```bibtex
@inproceedings{wang2026surfitr,
  author    = {Wang, Qizhou and Pang, Guansong and Leckie, Christopher},
  title     = {SurFITR: A Dataset for Surveillance Image Forgery Detection and Localisation},
  booktitle = {Proceedings of the 34th ACM International Conference on Multimedia},
  series    = {MM '26},
  year      = {2026},
  pages     = {16972--16979},
  doi       = {10.1145/3767308.3838668},
  url       = {https://doi.org/10.1145/3767308.3838668}
}
```
