![MITRA Logo](dm-logo-full.avif)

# MITRA-parallel: A Large-Scale Parallel Corpus for Sanskrit, Buddhist Chinese, and Tibetan

[![arXiv](https://img.shields.io/badge/arXiv-2601.06400-blue)](https://arxiv.org/pdf/2601.06400) [![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/)

## Overview

**MITRA-parallel** is a large-scale, sentence-aligned parallel corpus for Sanskrit, Buddhist Chinese, and Tibetan. The dataset is designed to support research in machine translation, semantic retrieval, and philological studies of Buddhist and classical Asian literature. It is introduced in the paper:

> **MITRA: A Large-Scale Parallel Corpus and Multilingual Pretrained Language Model for Machine Translation and Semantic Retrieval for Pāli, Sanskrit, Buddhist Chinese, and Tibetan**  
> Sebastian Nehrdich, Kurt Keutzer  
> [arXiv preprint](https://arxiv.org/pdf/2601.06400)

This repository includes:
- A corpus of 1.74 million parallel sentence pairs between Sanskrit, Chinese, and Tibetan
- Links to the model weights of domain-specific pretrained language models (Gemma 2 MITRA) for translation and semantic retrieval

## Data Structure

The parallel data is provided in the `mitra-parallel/tsv/` directory as `.tsv` files. Each file contains sentence-level alignments between two ancient Buddhist languages. The typical columns are:

- `src_segmentnr`: Source segment identifier
- `src_original`: Source sentence (e.g., Sanskrit, Chinese, or Tibetan)
- `tgt_segmentnr`: Target segment identifier
- `tgt_original`: Target sentence (aligned translation)

Example (tab-separated):
```
src_segmentnr	src_original	tgt_segmentnr	tgt_original
XXn693u_007:1	 namo buddhāyaḥ |	T02D2243:122b-4	སངས་རྒྱས་ལ་ཕྱག་འཚལ་ལོ་༎
```

## Pretrained Models

The MITRA project also provides three models, one base model and two finetuned models for semantic retrieval and translation:

- **Gemma 2 MITRA** (base model)
- **Gemma 2 MITRA-MT** (machine translation)
- **Gemma 2 MITRA-E** (semantic embedding)

**Model links:**

- [Gemma 2 MITRA on HuggingFace](https://huggingface.co/buddhist-nlp/gemma-2-mitra)
- [Gemma 2 MITRA-MT on HuggingFace](https://huggingface.co/buddhist-nlp/gemma-2-mitra-it)
- [Gemma 2 MITRA-E on HuggingFace](https://huggingface.co/buddhist-nlp/gemma-2-mitra-e)

## Citation
If you use this dataset or models, please cite:

```
@article{nehrdich2026mitra,
  title={MITRA: A Large-Scale Parallel Corpus and Multilingual Pretrained Language Model for Machine Translation and Semantic Retrieval for Pāli, Sanskrit, Buddhist Chinese, and Tibetan},
  author={Sebastian Nehrdich and Kurt Keutzer},
  journal={arXiv preprint},
  year={2026},
  url={https://github.com/dharmamitra/mitra-semantic-similarity}
}
```

## Acknowledgments
- The MITRA project is hosted at the Center for [Integrated Japanese Studies, Tohoku University](https://cijs.oii.tohoku.ac.jp/en/), supported by the [Tsadra Foundation](https://tsadra.org), and collaborative partners including [monlam.ai](http://monlam.ai) and the [Kumarajiva project](https://khyentsefoundation.org/kf-projects/kumarajiva-project/).
- For more information and updates, see the [project website](http://dharmamitra.org) 

## License

> [!IMPORTANT]
> **Non-commercial use only.** Commercial use of this dataset is not permitted.

The MITRA-parallel dataset is released under the [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License](https://creativecommons.org/licenses/by-nc-sa/4.0/) (CC BY-NC-SA 4.0). This means you are free to:
- Share — copy and redistribute the material in any medium or format
- Adapt — remix, transform, and build upon the material

Under the following terms:
- Attribution — You must give appropriate credit, provide a link to the license, and indicate if changes were made
- **NonCommercial — You may not use the material for commercial purposes**
- ShareAlike — If you remix, transform, or build upon the material, you must distribute your contributions under the same license as the original

This release was first published under CC BY-SA 4.0; since December 2026 it is distributed here under CC BY-NC-SA 4.0, like the rest of the repository.

For more details, see the full [LICENSE](../LICENSE) file.
