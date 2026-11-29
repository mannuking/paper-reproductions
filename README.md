# Seven Cross-Modal Retrieval & Educational-AI Papers — Reproduction Package

Reproduction of seven papers, implemented and **executed** on a CPU-only host
(8 cores, 7 GB RAM, no GPU). Every number in the report was measured here;
nothing is quoted from a paper except in columns explicitly labelled *paper
reports*.

## Download

| File | Size | What it is |
|---|---|---|
| `paper-reproductions.zip` | 428 MB | The complete package: every paper's implementation, results JSON, logs, per-epoch curves, the datasets used, the source PDFs, the vendored upstream repositories, and a `MANIFEST.txt` with a sha256 per file |
| `Reproduction_Report.pdf` | 0.6 MB | 27-page analysis: what was implemented, the algorithm, the math, the results, and the deviations — per paper |

Verify the archive after download:

```bash
sha256sum paper-reproductions.zip
unzip -t paper-reproductions.zip        # expect: No errors detected
```

## The seven papers

| # | Paper | Venue | Framework | Headline reproduced |
|---|---|---|---|---|
| P1 | How to teach and forget: Towards cross-modal semantic consistency for entity alignment | Inf. Process. & Manag. 63 (2026) 104694 | **original authors' code** | MRR **0.705 / 0.735**, H@1 0.615 / 0.640, H@10 0.910 / 0.965, H@50 1.000 / 0.995 |
| P2 | EduCross: Dual adversarial bipartite hypergraph learning for cross-modal retrieval in multimodal educational slides | Information Fusion 109 (2024) 102428 | re-implemented | figure→text mAP **0.063**, R@1 0.022, R@10 0.112 · text→figure mAP **0.083**, R@10 0.123 |
| P3 | Intelligent matching methods for educational resources under a multimodal deep learning framework | Systems and Soft Computing 8 (2026) 200470 | re-implemented | AUC **0.773**, macro-AUC 0.824, MRR 0.806, mAP 0.255, F1 0.706 |
| P4 | Cross-modal adaptive reconstruction of open education resources | Sci. Reports (2025) `s41598-025-15200-8` | re-implemented | R@1 **0.026**, R@5 0.095, R@10 0.183, mAP 0.085, MRR 0.085, dynamic-F1 0.026, NASA-TLX 82.3 |
| P5 | Intelligent educational decision-making system driven by multimodal data fusion and knowledge graphs | Sci. Reports (2025) `s41598-025-33066-8` | re-implemented | AUC **0.514**, accuracy 0.333, F1 0.500 — **at chance**, see below |
| P6 | Semantic Pre-Alignment and Ranking Learning With Unified Framework for Cross-Modal Retrieval | IEEE TCSVT 34(7):6503 (2024) | re-implemented | MAP **0.100** (image→text 0.067, text→image 0.133), R@1 0.452 |
| P7 | Image Sensor-Supported Multimodal Attention Modeling for Educational Intelligence | Sensors 25(10):5640 (2025) | re-implemented | ROUGE-L **0.258 / 0.272 / 0.289** across the three tasks |

## How to read the gaps

The gaps are **data and scope**, not compute, and each is stated per paper in
§3 of the report:

* **P1** — the knowledge graph was reduced to fit 7 GB of RAM (the full graph
  needs ~1.6 GB of per-edge attention tensors per GAT layer at the paper's
  width); only one of the paper's four splits was run.
* **P3** — the released dataset ships **no instance-level labels**, so the
  alignment and the engagement target are re-derived.
* **P4** — the paper's data (Sichuan Open Education Platform) is under
  institutional governance and not public; a substitute corpus was used.
* **P5** — a genuine **negative finding**: on DREAM's official split every one
  of six representations measured out-of-sample scores 0.50–0.53 AUC (hashed
  bag-of-words 0.532, TF-IDF 1–2 gram 0.531, TF-IDF minus context 0.532,
  SVD-256 0.526, mean-pooled distilbert cosine 0.500, masked-LM
  pseudo-log-likelihood 0.496). The task's gold answer is a dialogue
  *inference*, which no lexical feature can reach; the data was verified
  correct by hand.
* **P2** — two of the paper's six courses were obtainable (the other lecture
  videos would not download from this host).
* **P7** — the paper's dataset is on request and its baselines are API models;
  the reproduced run is internally consistent but not comparable in absolute
  terms.

## Defects found and fixed

33 defects, every one surfaced by *running* the code — 2 in the original
upstream TeFo source, the rest in the re-implementations. `REPAIRS.md` lists
each with file, symptom and fix.

## Contents of `paper-reproductions.zip`

```
p1_tefo/ … p7_edumam/     per-paper implementation, spec.md, REPRODUCTION.md,
                           requirements.txt, results/*.json, curve files, logs
common/                    shared metric module + shared results schema
upstream/                  the original TeFo repo, the P2 baseline repo, the
                           LPM dataset repo
papers/_pdfs/              the seven source papers
tools/                     serial runner, report builders, ZIP builder,
                           resumable downloader, Drive-upload helper
REPAIRS.md                 every defect, with file, symptom and fix
DATA_MANIFEST.md           every dataset and checkpoint: size, source, how it
                           was verified
REPORT.md  summary.csv     machine-readable summary of the results JSONs
Reproduction_Report.pdf    the full analysis report
MANIFEST.txt               sha256 of every file in the archive
logs/                      raw stdout of each executed run
```

**Excluded for size, re-fetchable with one command** (documented in
`DATA_MANIFEST.md`): the full 2.0 GB MMKG bundle, the 2.6 GB raw lecture
videos and the 1.8 GB feature pickles. The *reduced* graph and pickle that P1's
run actually consumed are included.

## Reproducing

```bash
cd p1_tefo  && python run_tefo.py --harvest-only --data-choice DBP15K --data-split fr_en
cd p3_aegsbmn && python train.py --epochs 12 --subset 1000 --models multimodal --ablation 1 --tag full
cd p5_cifnet && python train.py --dataset dream --epochs 10 --max-train 8000 --max-test 3000
cd p7_edumam && python train.py --epochs 3 --subset 0.15 --seed 42 --mode all
cd p2_educross && python train.py --seed 42 --epochs 100 --batch-size 8
cd p4_dkgcmr && python train.py --subset small --seed 42 --epochs 2 --batch-size 32 --max-sessions 3000
cd p6_url && python train.py --dataset pascal --stage1-epochs 30 --stage2-epochs 30
```

All runs are seeded (42) and record their environment into the results JSON.

**Author:** Jai Kumar Meena (26/RCO/002), M.Tech by Research, DGST, Delhi
Technological University. Prepared for Prof. Gull Kaur.
