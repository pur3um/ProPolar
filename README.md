# ProPolar: Progressive Polar Decomposition for Implicit Neural Representations

> **ProPolar: Progressive Polar Decomposition for Implicit Neural Representations**
>
> Pureum Kim, Younggeon Ryu, Dongyoon Lee, Hae Beom Lee<sup>†</sup>, Kyong Hwan Jin<sup>†</sup>
>
> Korea University, [IPA Lab](https://ipa.korea.ac.kr/)
>
> <sup>†</sup>Corresponding authors
>
> **NeurIPS 2026**

[![Project Page](https://img.shields.io/badge/Project-Page-blue.svg)](https://pur3um.github.io/ProPolar/)
[![arXiv](https://img.shields.io/badge/arXiv-2611.33567-b31b1b.svg)](https://arxiv.org/abs/2611.33567)
[![Code](https://img.shields.io/badge/Code-progressive--inrs-black.svg?logo=github)](https://github.com/pur3um/progressive-inrs)

This repository hosts the **project page** for ProPolar. ProPolar orthogonalizes momentum within a low-rank
subspace whose rank grows during INR training, and holds the peak learning rate until the rank saturates.

## Authors

| Author | Affiliation |
| --- | --- |
| Pureum Kim | Korea University, IPA Lab |
| Younggeon Ryu | Korea University, IPA Lab |
| Dongyoon Lee | Korea University, IPA Lab |
| Hae Beom Lee<sup>†</sup> | Korea University, IPA Lab |
| Kyong Hwan Jin<sup>†</sup> | Korea University, IPA Lab |

<sup>†</sup>Corresponding authors

## Links

- **Project page**: https://pur3um.github.io/ProPolar/
- **Paper**: [arXiv:2611.33567](https://arxiv.org/abs/2611.33567)
- **Code**: https://github.com/pur3um/progressive-inrs

## BibTeX

```bibtex
@misc{kim2026propolarprogressivepolardecomposition,
      title={ProPolar: Progressive Polar Decomposition for Implicit Neural Representations}, 
      author={Pureum Kim and Younggeon Ryu and Dongyoon Lee and Hae Beom Lee and Kyong Hwan Jin},
      year={2026},
      eprint={2611.33567},
      archivePrefix={arXiv},
      primaryClass={cs.CV},
      url={https://arxiv.org/abs/2611.33567}, 
}
```

## Site structure

| Path | Content |
| --- | --- |
| `index.html` | The page |
| `static/css/propolar.css` | Page styles on top of the template's `index.css` |
| `static/js/propolar.js` | Comparison sliders, NeRF table tabs, lightbox, and the schedule plot |
| `static/js/index.js` | BibTeX copy and scroll-to-top from the template, without jQuery |
| `static/images/` | Figures extracted from the paper PDF at their original resolution |

## Acknowledgements

Built on the [Academic Project Page Template](https://github.com/eliahuhorwitz/Academic-project-page-template) by Eliahu Horwitz, adapted from the [Nerfies](https://nerfies.github.io) project page, following the layout of the [TAG project page](https://hyeon-cho.github.io/TAG/).

## License

The website source is released under [CC BY-SA 4.0](http://creativecommons.org/licenses/by-sa/4.0/).
