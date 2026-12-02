# GarmentoPIA: Generating garment pattern models using intelligent agents

![GarmentoPIA pipeline from garment drafting literature to an executable pattern model, with generated 2D pattern panels and CLO3D simulations for a range of garments](img/header.jpg)

Official repository of [GarmentoPIA: Generating garment pattern models using intelligent agents](https://doi.org/10.26599/CVM.2026.9450567). Provides the agent prompt templates and the domain-specific language (DSL) message from the paper. The paper is published open access under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), and the material here is provided under the same license (see [LICENSE](LICENSE)).

| :zap:        Our GarmentoPIA paper was published in *Computational Visual Media*! It is open access on [IEEE Xplore](https://ieeexplore.ieee.org/document/11679561).   |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

## Abstract

Parametric garment pattern models are widely used to generate 2D and 3D garment representations in reconstruction and simulation tasks. However, existing models are often difficult to adapt for specific purposes due to limited variations in base pattern shapes and the rigid, hardcoded handling of body and garment measurements. To address these challenges, we propose GarmentoPIA, a system that semi-automatically generates parametric garment pattern models from garment drafting literature using an LLM-based intelligent agent module. With GarmentoPIA, users can select garment drafting references and generate various pattern models that incorporate tailoring parameters specified in the source material. To improve adaptability across references, the system employs a prompt self-refinement mechanism that iteratively updates its instructions during model generation. This generation process is preceded by a manual preprocessing phase that first normalizes raw drafting instructions into a structured format. We furthermore introduce a garment domain-specific language (DSL), composed of explicit function calls corresponding to drafting components, to produce executable models that, once generated, run independently of any LLM—enhancing usability and accessibility. We validate the effectiveness of our approach through quantitative and qualitative evaluations.

## Docs

Provided in the [`./prompts`](prompts/) folder

1. Agent prompt templates and how they are assembled: [Prompts](prompts/README.md)
2. DSL naming rule, `Function_List`, and usage priority: [DSL message](prompts/dsl_message.txt)

## Citation

If you use GarmentoPIA in your research, consider citing our paper.

M. Yeom, R. Shin, and S.-H. Lee, “GarmentoPIA: Generating garment pattern models using intelligent agents,” *Computational Visual Media*, vol. 12, no. 4, pp. 959–987, Aug. 2026, doi: [10.26599/CVM.2026.9450567](https://doi.org/10.26599/CVM.2026.9450567).

```bibtex
@article{GarmentoPIA2026,
  author = {Yeom, Mingi and Shin, Rimsoo and Lee, Sung-Hee},
  title = {{GarmentoPIA}: Generating garment pattern models using intelligent agents},
  journal = {Computational Visual Media},
  year = {2026},
  month = aug,
  volume = {12},
  number = {4},
  pages = {959--987},
  publisher = {Tsinghua University Press},
  doi = {10.26599/CVM.2026.9450567},
  keywords = {garment pattern modeling, prompt refinement, domain-specific language (DSL), large language model (LLM)}
}
```

## Contact

For inquiries regarding the paper, contact Mingi Yeom ([mingiyeom11@gmail.com](mailto:mingiyeom11@gmail.com)).
