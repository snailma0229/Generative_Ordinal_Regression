# GoR: A UNIFIED AND EXTENSIBLE GENERATIVE FRAMEWORK FOR ORDINAL REGRESSION

**Hongxu Ma**¹*†, **Han Zhou**⁴*, **Kai Tian**¹, **Xuefeng Zhang**², **Chunjie Chen**², **Han Li**², **Jihong Guan**³, **Shuigeng Zhou**¹‡

¹ Fudan University, ² Kuaishou Technology, ³ Tongji University,  
⁴ Shanghai University of Finance and Economics

\* Both authors contributed equally to this research  
† Work done during the internship at Kuaishou Technology
‡ Corresponding author

---

## 🔗 NOTE! Code is currently being reorganized and will be released soon.

## Abstract

Ordinal Regression (OR), which predicts the target values with inherent order, underpins a wide spectrum of applications within diverse domains. The intrinsic ordinal structure and non-stationary inter-class boundaries make OR fundamentally more challenging than conventional classification or regression. Existing approaches, predominantly based on Continuous Space Discretization (CSD), struggle to model these ordinal relationships, but are hampered by boundary ambiguity. Alternative rank-based methods, while effective, rely on implicit order dependencies and suffer from the rigidity of fixed binning. Inspired by the advances of generative language models, we propose **G**enerative **O**rdinal **R**egression (**GoR**), a novel generative paradigm that reframes OR as a sequential generation task. GoR autoregressively predicts ordinal segments until a dynamic ⟨EOS⟩, explicitly capturing ordinal dependencies while enabling adaptive resolution and interpretable step-wise refinement. To support this process, we theoretically establish a bias–variance decomposed error bound and propose the **Co**verage–**Di**stinctiveness Index (**CoDi**), a principled metric for vocabulary construction that balances quantization bias against statistical variance. The GoR framework is model-agnostic, ensuring broad compatibility with arbitrary task-specific architectures. Moreover, it can be seamlessly integrated with established optimization strategies for generative models at a negligible adaptation cost.

### Key Features

- **Theoretical Foundation**: The framework establishes a bias-variance decomposed error bound and introduces the **Coverage-Distinctiveness Index (CoDi)**, a principled metric for vocabulary construction that balances quantization bias against statistical variance.
- **Model-Agnostic Design**: GoR is compatible with arbitrary task-specific architectures and can be seamlessly integrated with established optimization strategies for generative models at minimal adaptation cost.
- **Advantages Over Existing Methods**: The approach addresses limitations of CSD-based methods that struggle with boundary ambiguity and suffer from the rigidity of fixed binning. It also improves upon rank-based methods that rely on implicit order dependencies.

### Performance

Extensive experiments on 17 diverse ordinal regression benchmarks across six major domains demonstrate GoR's powerful generalization and consistent superiority over SOTA OR methods.

## Citation 💖

If you find GoR useful for your project or research, welcome to 🌟 this repo and cite our work using the following BibTeX:

```bibtex
@article{ma2025gor,
  title   = {GoR: A Unified and Extensible Generative Framework for Ordinal Regression},
  author  = {Hongxu Ma and Han Zhou and Kai Tian and Xuefeng Zhang and Chunjie Chen and Han Li and Jihong Guan and Shuigeng Zhou},
  journal = {arXiv preprint}, 
  year    = {2025}
}
```
