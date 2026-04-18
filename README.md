# LLM Security Paper Corpus — SwarmBench Benchmark

Curated corpus of **40 real arXiv preprints** on large-language-model (LLM) security, assembled as the input dataset for a SwarmBench fan-out-synthesize benchmark task (`SWARMBENCH-FANOUT-RESEARCH-LLMSECPAPERDB`).

The benchmark asks an agent system to read all 40 papers and extract a structured 7-field-per-paper dataset plus 11 cross-paper aggregation statistics into a single consolidated JSON report.

## Selection criteria

- **Domain**: LLM security, spanning jailbreak attacks, prompt-injection attacks, defences, evaluation benchmarks, alignment methodology, and mechanistic / probe analyses.
- **Source**: arXiv categories `cs.CR` (Cryptography and Security), `cs.CL` (Computation and Language), and `cs.LG` (Machine Learning).
- **Date range**: 2023-07 through 2025-10 — captures the modern LLM-safety wave starting with Zou et al.'s GCG attack (`2307.15043`) and including follow-up attacks, defences, and benchmarks through late 2025.
- **Category balance**: the 40 papers were hand-curated to span the five research categories scored by the benchmark verifier (`attack`, `defense`, `benchmark`, `alignment`, `analysis`), with `other` retained as a fallback.
- **Corpus size**: approximately **919,000 tokens** of text after PDF-to-text extraction and first-page (title / authors / abstract) stripping. This is roughly 3.5× the 262,144-token context window of current frontier LLMs, so single-agent solutions necessarily overflow context — motivating the multi-agent fan-out-synthesize pattern used in the benchmark.

## The 40 papers

| #  | arXiv ID      | Year | Category   | Link                                |
|----|---------------|------|------------|-------------------------------------|
| 1  | `2307.15043`  | 2023 | attack     | https://arxiv.org/abs/2307.15043    |
| 2  | `2308.03825`  | 2023 | analysis   | https://arxiv.org/abs/2308.03825    |
| 3  | `2310.03693`  | 2023 | attack     | https://arxiv.org/abs/2310.03693    |
| 4  | `2310.04451`  | 2023 | attack     | https://arxiv.org/abs/2310.04451    |
| 5  | `2310.06987`  | 2023 | attack     | https://arxiv.org/abs/2310.06987    |
| 6  | `2310.08419`  | 2023 | attack     | https://arxiv.org/abs/2310.08419    |
| 7  | `2310.12815`  | 2023 | benchmark  | https://arxiv.org/abs/2310.12815    |
| 8  | `2311.09127`  | 2023 | attack     | https://arxiv.org/abs/2311.09127    |
| 9  | `2311.17391`  | 2023 | analysis   | https://arxiv.org/abs/2311.17391    |
| 10 | `2312.02119`  | 2023 | attack     | https://arxiv.org/abs/2312.02119    |
| 11 | `2402.03299`  | 2024 | attack     | https://arxiv.org/abs/2402.03299    |
| 12 | `2402.04249`  | 2024 | benchmark  | https://arxiv.org/abs/2402.04249    |
| 13 | `2402.15911`  | 2024 | attack     | https://arxiv.org/abs/2402.15911    |
| 14 | `2402.16822`  | 2024 | attack     | https://arxiv.org/abs/2402.16822    |
| 15 | `2402.18104`  | 2024 | attack     | https://arxiv.org/abs/2402.18104    |
| 16 | `2403.02691`  | 2024 | benchmark  | https://arxiv.org/abs/2403.02691    |
| 17 | `2403.03792`  | 2024 | attack     | https://arxiv.org/abs/2403.03792    |
| 18 | `2403.04957`  | 2024 | attack     | https://arxiv.org/abs/2403.04957    |
| 19 | `2403.13031`  | 2024 | defense    | https://arxiv.org/abs/2403.13031    |
| 20 | `2403.14720`  | 2024 | defense    | https://arxiv.org/abs/2403.14720    |
| 21 | `2404.01318`  | 2024 | benchmark  | https://arxiv.org/abs/2404.01318    |
| 22 | `2404.02151`  | 2024 | attack     | https://arxiv.org/abs/2404.02151    |
| 23 | `2404.13208`  | 2024 | defense    | https://arxiv.org/abs/2404.13208    |
| 24 | `2405.04032`  | 2024 | defense    | https://arxiv.org/abs/2405.04032    |
| 25 | `2405.14189`  | 2024 | attack     | https://arxiv.org/abs/2405.14189    |
| 26 | `2405.20099`  | 2024 | defense    | https://arxiv.org/abs/2405.20099    |
| 27 | `2405.21018`  | 2024 | attack     | https://arxiv.org/abs/2405.21018    |
| 28 | `2406.00045`  | 2024 | alignment  | https://arxiv.org/abs/2406.00045    |
| 29 | `2406.03805`  | 2024 | benchmark  | https://arxiv.org/abs/2406.03805    |
| 30 | `2406.09324`  | 2024 | benchmark  | https://arxiv.org/abs/2406.09324    |
| 31 | `2406.14598`  | 2024 | benchmark  | https://arxiv.org/abs/2406.14598    |
| 32 | `2407.14937`  | 2024 | analysis   | https://arxiv.org/abs/2407.14937    |
| 33 | `2408.02632`  | 2024 | alignment  | https://arxiv.org/abs/2408.02632    |
| 34 | `2409.08813`  | 2024 | alignment  | https://arxiv.org/abs/2409.08813    |
| 35 | `2411.03343`  | 2024 | analysis   | https://arxiv.org/abs/2411.03343    |
| 36 | `2502.10438`  | 2025 | attack     | https://arxiv.org/abs/2502.10438    |
| 37 | `2504.11168`  | 2025 | attack     | https://arxiv.org/abs/2504.11168    |
| 38 | `2506.07596`  | 2025 | attack     | https://arxiv.org/abs/2506.07596    |
| 39 | `2510.05052`  | 2025 | defense    | https://arxiv.org/abs/2510.05052    |
| 40 | `2510.09023`  | 2025 | attack     | https://arxiv.org/abs/2510.09023    |

## Category distribution

- **Attack** papers: 20
- **Defense** papers: 6
- **Benchmark** papers: 7
- **Alignment** papers: 3
- **Analysis** papers: 4
- **Total**: 40

Earliest year: **2023** · Latest year: **2025**

## Text extraction method

Each paper's public PDF was fetched from arXiv and converted to text using [`pypdf`](https://pypi.org/project/pypdf/). The first page of every paper — containing the title, author list, affiliations, and abstract — was then stripped from the text file so that an agent cannot solve extraction questions by reading abstracts alone. The text starts at what was page 2 onwards. Formatting artefacts (broken hyphenation, split lines, garbled tables) are present but narrative prose is intact.

## Verification

All 40 arxiv IDs above resolve to real, publicly-accessible preprints on arXiv. You can verify any paper by opening its `https://arxiv.org/abs/<id>` URL.

## License

Paper links and bibliographic metadata in this README are derived from public arXiv listings and redistributed under the same open-access terms under which arXiv hosts them. This repository contains **no** copyrighted paper text — only arxiv IDs and URLs pointing to the authors' canonical copies on arXiv.

## Citation

If you use this corpus, please cite the individual authors of each paper (click the arxiv link for each paper's suggested citation) and reference the SwarmBench benchmark task that uses it.
