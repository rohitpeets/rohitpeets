# Rohitpreet Singh

CS student at McNeese State University (B.S., expected May 2028). I build RAG and document-intelligence systems, and lately some embedded hardware.

## Experience

- **Software Engineering Extern, pharmaceutical client (via Extern)** (May 2026 – Sep 2026)
  Built header-rule segmentation for merged pharma PDF batches. On a synthetic benchmark it finds 96% of 738 document boundaries (F1 0.905) with 80% fewer model calls than one LLM call per page.
- **Undergraduate Research Fellow, LaACES (NASA / Louisiana Space Grant Consortium)** (Aug 2026 – Present)
  Built and calibrated a diode temperature sensor and a C/C++ datalogger on an Arduino Mega. In a 35-minute unattended ground test it logged 2,120 samples at 1 Hz with a continuous GPS fix. The final payload is planned to fly to about 100,000 ft in Spring 2027.
- **Assistant Operations Manager / Procurement Manager, Teja Singh & Sons** (2023, 2025)
  Reconciled $900K+ in payments for 300+ farmers with zero errors.

## Selected projects

- **[CS Internships & Career Guide](https://github.com/rohitpeets/cs-internships-and-career-guide)** ([live site](https://rohitpeets.github.io/cs-internships-and-career-guide/))
  Job board that collects CS and CE internships from 1,083 company job boards across eight hiring systems and tags each posting for sponsorship, citizenship and clearance rules. An official McNeese ACM chapter initiative, with 59 automated tests.
- **[Self-Correcting Legal Research System](https://github.com/rohitpeets/A-Self-Correcting-Legal-Research-System)**
  RAG over CUAD legal contracts with LLM query routing, BM25 + dense retrieval fused by RRF, cross-encoder reranking, and an LLM-as-judge check that makes the system abstain on unsupported answers. On 1,242 questions from CUAD's 102-contract test split, hybrid retrieval beats keyword and semantic search (recall@10 0.77 vs 0.73 and 0.74, p < 0.01). After reranking to the top 5, all three land within about 1 point.
- **[Pharma Document Extraction & RAG](https://github.com/rohitpeets/pharma-document-extraction-rag)**
  Extracts text from digital and scanned pharma PDFs and makes it searchable. Compares Tesseract, PaddleOCR and EasyOCR on the same pages, and measures the final pipeline on a frozen synthetic benchmark.
- **[Provenance Guard](https://github.com/rohitpeets/provenance-guard)**
  Flask API that combines an LLM judgment with stylometry and returns "uncertain" when the two disagree. Nine boundary tests check the score thresholds.
- **[TakeMeter](https://github.com/rohitpeets/takemeter)**
  DistilBERT (66M) fine-tuned on 288 hand-labeled r/soccer comments. It statistically matches a 120B zero-shot LLM on macro F1 (0.54 vs 0.52, 5-fold CV).
- **[StudentBuddy](https://github.com/rohitpeets/StudentBuddy)**
  RAG chatbot over 141 review chunks for 10 professors. Fixed a silent accuracy bug by switching ChromaDB from L2 to cosine distance.
- **[CineLog](https://github.com/rohitpeets/CineLogApi)**
  Added duplicate prevention and tests to a watchlist feature in a CodePath Flask/SQLAlchemy codebase, working through six code review comments.

## Leadership

- **Founder & VP, McNeese Aerospace and Rocketry Society (MARS)** (Nov 2026 – Present)
  High-power rocketry club working toward L1/L2 certifications. AIAA chartering in process.

## Currently

- Preparing the final LaACES balloon payload for Spring 2027.
- Building a Redis-style key-value server in C/C++, starting from a TCP server on Linux.
- Rebuilding an ESP32 quadcopter that flies on a custom ESP-NOW radio link instead of a commercial transmitter.
- Leading ICPC practice at McNeese after competing in the 2026 South Central regional.

## Contact

- LinkedIn: https://www.linkedin.com/in/rohitpreet-singh-swe/
- Email: rohitsandha6520@gmail.com
