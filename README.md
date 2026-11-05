# Rohitpreet Singh

CS student at McNeese State University (B.S., expected May 2028). I build RAG and document-intelligence systems, and lately some embedded hardware.

## Experience

- **Software Engineering Extern, Pharma partner project (via Extern)** (May 2026 – Sep 2026)
  Built header-rule segmentation for merged pharma PDF batches. It finds 96% of document boundaries (F1 0.91 over 738 boundaries) with 80% fewer model calls than one LLM call per page.
- **Undergraduate Research Assistant, LaACES (NASA / Louisiana Space Grant Consortium)** (Aug 2026 – Present)
  Writing a C/C++ datalogger on an Arduino Mega for a balloon flight to about 100,000 ft.
- **Assistant Operations Manager / Procurement Manager, Teja Singh & Sons** (2023, 2025)
  Reconciled $900K+ in payments for 300+ farmers with zero errors.

## Selected projects

- **[Self-Correcting Legal Research System](https://github.com/rohitpeets/A-Self-Correcting-Legal-Research-System)**
  RAG over CUAD legal contracts with LLM query routing, BM25 + dense retrieval fused by RRF, cross-encoder reranking, and an LLM-as-judge check that makes the system abstain on unsupported answers. On 1,242 questions from CUAD's 102-contract test split, hybrid retrieval beats keyword and semantic search (recall@10 0.77 vs 0.73 and 0.74, p < 0.01).
- **[Pharma Document Extraction & RAG](https://github.com/rohitpeets/pharma-document-extraction-rag)**
  Extracts text from digital and scanned pharma PDFs and makes it searchable. Compares Tesseract, PaddleOCR and EasyOCR on the same pages, and measures the final pipeline on a frozen synthetic benchmark.
- **[Provenance Guard](https://github.com/rohitpeets/provenance-guard)**
  Flask API that combines an LLM judgment with stylometry and returns "uncertain" when the two disagree. Nine boundary tests cover every score threshold.
- **[TakeMeter](https://github.com/rohitpeets/takemeter)**
  DistilBERT (66M) fine-tuned on 288 hand-labeled r/soccer comments. It matches a 120B zero-shot LLM on macro F1 (0.54 vs 0.52, 5-fold CV) and leads on Analysis and Humor.
- **[StudentBuddy](https://github.com/rohitpeets/StudentBuddy)**
  RAG chatbot over 141 review chunks for 10 professors. Fixed a silent accuracy bug by switching ChromaDB from L2 to cosine distance.
- **[CineLog](https://github.com/rohitpeets/CineLogApi)**
  Shipped a watchlist feature end to end in a team Flask/SQLAlchemy codebase, through a full code-review cycle.

## Currently

- Building a Redis-style key-value server in C/C++, starting from a TCP server on Linux.
- Building the LaACES balloon datalogger (GPS, temperature, SD-card CSV logging).
- Extending an ESP32 quadcopter I built, which flies on a custom ESP-NOW radio link instead of a commercial transmitter.
- Preparing for ICPC.

## Contact

- LinkedIn: https://www.linkedin.com/in/rohitpreet-singh-swe/
- Email: rsingh5@mcneese.edu
