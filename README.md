# MITRA-parallel

[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/)

Parallel corpora of classical Buddhist literature, mined and released by the
[Dharmamitra](https://dharmamitra.org) project.

> [!IMPORTANT]
> **Non-commercial use only.** MITRA-parallel is licensed under
> [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).
> Commercial use is not permitted. See [License](#license).

- **[`v3/`](v3/)** — current release (October 2026): 1,690,655 aligned
  records (Sanskrit–Tibetan, Sanskrit–Chinese, Chinese–Tibetan), every
  alignment checked pair by pair by a trained post-corrector, plus spans that
  v2 missed. See [`v3/README.md`](v3/README.md).
- **[`v2/`](v2/)** — previous release (2026): trilingual Sanskrit–Tibetan,
  Sanskrit–Chinese, and Chinese–Tibetan corpus of 1,693,730 aligned records
  (2,338,400 segment pairs), mined with a pivot-free embedding-based
  span-mining pipeline, decontaminated against the published evaluation
  suite, and exactly deduplicated. See [`v2/README.md`](v2/README.md) for
  statistics, record schema, and cleaning details.
- **[`v1/`](v1/)** — the previous release (1.74M sentence pairs) together
  with the multilingual retrieval evaluation benchmarks
  ([`v1/eval/`](v1/eval/)).

Fine-tuned translation and embedding models are available in the
[MITRA Qwen3.5 collection](https://huggingface.co/collections/buddhist-nlp/mitra-qwen35-2026)
on Hugging Face. The parallel data can be explored interactively at
[dharmamitra.org/db](https://dharmamitra.org/db).

## License

Unless noted otherwise, the contents of this repository (`v1/`, `v2/`, `v3/`)
are released under the
[Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License](https://creativecommons.org/licenses/by-nc-sa/4.0/)
(CC BY-NC-SA 4.0). The full legal text is in [`LICENSE`](LICENSE).

- **NonCommercial (NC)** — you may **not** use the material for commercial
  purposes.
- **Attribution (BY)** — you must give appropriate credit, provide a link to
  the license, and indicate if changes were made.
- **ShareAlike (SA)** — if you remix, transform, or build upon the material,
  you must distribute your contributions under the same license.

`v1/` was first released under CC BY-SA 4.0; since December 2026 it is
distributed here under CC BY-NC-SA 4.0, like the rest of the repository. The
reference translations in [`v2/evaluation/`](v2/evaluation/) come from
third-party sources and remain subject to the terms of those sources; see
the [attribution notes](v2/evaluation/README.md#attribution) there.
