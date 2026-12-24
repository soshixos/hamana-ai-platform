🌐 Live demo: https://soshixos.github.io/hamana-ai-platform/

# Hamana AI Platform — Prototipe

> **English summary:** A working prototype of an end-to-end AI/ML platform for SaaS and enterprise — RAG agent with citations, real ML training and evaluation lab, deployment pipeline with accuracy gate and rollback, plus 18 more modules (vision, forecasting, LoRA fine-tuning, MCP orchestration, inference optimization, API playground, evaluation arena, security audit, explainability, AutoML, feature store, labeling, cost & carbon, agent builder). Built December 2026 by Yuni Agung Saputra to demonstrate AI/ML Engineer skills for the AI / Machine Learning Engineer role at PT Trans Hamana Teknologi (Glints). It is a prototype — not employment, not production, and not real company data.

## Penjelasan jujur (baca dulu)

Prototipe ini dibuat **Desember 2026** sebagai bukti skill untuk melamar **AI / Machine Learning Engineer — PT Trans Hamana Teknologi**.
Prototipe ini **BUKAN**:
- pengalaman kerja di PT Trans Hamana Teknologi atau perusahaan manapun,
- sistem produksi yang sedang berjalan,
- data operasional nyata (8 dokumen knowledge base adalah konten sample yang saya tulis untuk keperluan demo).

Yang **BENAR** dari prototipe ini:
- Platform interaktif 22 modul yang benar-benar bisa dipakai — agen RAG menjawab dengan sitasi, ML Lab benar-benar melatih model (Logistic Regression, k-NN, Naive Bayes) dan mencatat eksperimen, pipeline deploy berjalan dengan gate akurasi ≥85% dan rollback.
- Versi live di GitHub Pages adalah export statis dari Space yang sama (file `docs/index.html`, 2,03 MB) — tampilannya sama persis, sudah terverifikasi langsung 24 Des 2026 pukul 17.58 WIB.
- Desainnya memetakan tugas-tugas di lowongan ke bukti yang bisa didemo.

## Lowongan → bukti di prototipe

| Persyaratan / tugas lowongan | Bukti di prototipe |
|---|---|
| AI Agent & aplikasi berbasis LLM | Modul Agent — agen RAG menjawab hanya dari 8 dokumen, dengan sitasi chunk, skor relevansi, dan latensi |
| RAG: LLM, embeddings, vector database | Modul Agent + Knowledge Base — retrieval TF-IDF atas 15 chunk dengan sitasi. **Jujur: retrieval memakai TF-IDF, bukan embedding vector / vector DB sungguhan** |
| Integrasi model AI dengan API, database, dan tools eksternal | Modul API Playground — 5 endpoint (`/ask`, `/predict`, `/detect`, `/forecast`, `/embed`) yang bisa dijalankan, lengkap dengan copy cURL; modul MCP Orchestrator — workflow pemanggilan tool berurutan dengan log |
| Orkestrasi AI workflow & model | Modul MCP Orchestrator, Agent Builder (canvas drag-node, run nyata dengan log), Model Registry v2 (lineage, staging→prod, rollback history) |
| Preprocessing data & penyiapan dataset | Modul Dataset Studio — median imputation, IQR clip, normalisasi, stratified split, distribusi sebelum/sesudah; modul Feature Store — freshness TTL, lineage, point-in-time join |
| Mengembangkan, melatih & mengevaluasi model ML | Modul ML Lab — Logistic Regression, k-NN, Naive Bayes untuk prediksi churn, dengan loss curve, confusion matrix, feature weights, dan experiment tracker |
| PoC untuk kebutuhan AI klien | Seluruh platform ini adalah PoC end-to-end: dari eksperimen sampai deployment |
| Optimasi & deployment model | Modul Inference Optimizer (lokal vs cloud, FP16/INT8/INT4, gauge GPU) dan Deploy & Monitoring (pipeline 5 tahap, gate akurasi ≥85%, endpoint `/predict`, grafik latensi, registry, rollback) |
| Evaluasi akurasi, latensi, reliabilitas, konsumsi resource | Modul Evaluation Arena (9 tes dengan verdict), Cost & Carbon (estimasi biaya + jejak karbon, budget alert), Live Traffic Simulator (injeksi error/latensi + autoscaling visual) |
| Dokumentasi eksperimen & implementasi | Experiment tracker di ML Lab + AutoML (random/grid search dengan parallel coordinates, trial terbaik masuk tracker) |
| Python, SQL, Git, Linux, Docker | Python untuk logika ML (di ML Lab); SQL dipakai di modul data; repo ini di Git; Docker ada di skill saya — **jujur: versi live ini statis (satu file HTML), jadi tidak ada backend FastAPI sungguhan** |
| Pendidikan minimal SMA/SMK; pengalaman 1–2 th AI/ML | S1 Agroteknologi (Jan 2026, di atas minimum). Pengalaman formal 1–2 th **belum ada** — saya baru membangun AI/ML sejak Nov–Des 2026; prototipe ini bukti kerja praktiknya, bukan klaim pengalaman |
| Plus: fine-tuning, LoRA/QLoRA | Modul Fine-tuning Lab — LoRA/QLoRA (rank, alpha, LR, kuantisasi), loss curve, estimasi VRAM dan perbandingan GPU/CUDA |
| Plus: computer vision & object detection | Modul Vision Studio — 3 scene, bounding box animasi dengan confidence; threshold mengatur precision/recall/mAP |
| Plus: time-series / predictive maintenance | Modul Predictive Maintenance — forecast Holt-Winters, deteksi anomali, health score, RUL |
| Plus: MLOps & model monitoring | Modul Deploy & Monitoring + Model Registry v2 + Drift (PSI, badge notifikasi) |
| Plus: n8n / workflow automation | Modul Agent Builder & MCP Orchestrator — workflow visual; **jujur: bukan n8n sungguhan**, polanya sama: node → tool → output dengan log |

## Arsitektur

```mermaid
flowchart LR
    subgraph IN["Masuk"]
        DOC[Dokumen\nknowledge base]
        DATA[Dataset\nchurn]
        IMG[Scene\nvision]
    end
    subgraph P["Proses (di browser)"]
        RAG[RAG TF-IDF\n+ sitasi]
        ML[ML Lab\nLogReg / k-NN / NB]
        ORC[MCP + Agent Builder\norkestrasi tool]
    end
    subgraph OUT["Keluar"]
        ANS[Jawaban\n+ sitasi]
        EXP[Experiment\ntracker]
        DEP[Deploy\n+ rollback]
    end
    DOC --> RAG --> ANS
    DATA --> ML --> EXP
    EXP --> DEP
    IMG --> ORC
```

## Cara melihat demo

Tidak perlu install apa pun — buka live demo di https://soshixos.github.io/hamana-ai-platform/

Lokal (opsional):

```bash
cd hamana-ai-platform/docs
python3 -m http.server 8000   # lalu buka http://localhost:8000/
```

Coba dulu: modul **Agent** (tanya "Syarat gerbang evaluasi sebelum deploy?"), **ML Lab** (latih model lalu "Catat eksperimen"), dan **Pusat Kendali** (6 KPI + timeline live).

## Skrip demo interview (3 menit)

1. **(30 dtk)** "Lowongan ini butuh AI/ML Engineer yang membawa eksperimen sampai production. Saya membangun platform ini supaya saya bisa menunjukkan cara saya berpikir end-to-end, bukan cuma klaim di CV."
2. **(60 dtk)** Buka modul Agent: tanya sesuatu, tunjukkan jawaban dengan sitasi chunk + skor relevansi. Lalu ML Lab: latih model, tunjukkan loss curve dan confusion matrix, catat eksperimen ke tracker.
3. **(60 dtk)** Buka Deploy & Monitoring: tunjukkan pipeline 5 tahap dengan gate akurasi ≥85%, uji endpoint `/predict`, lalu rollback. Buka Evaluation Arena: 9 tes dengan verdict.
4. **(30 dtk)** "Ini prototipe yang saya bangun Desember 2026 untuk mendemonstrasikan skill — bukan pengalaman kerja atau sistem produksi. Kalau ada akses ke proses nyata, langkah pertama saya adalah memahami datanya sebelum melatih apa pun."

## Keterbatasan (jujur)

- Versi live ini **statis** (satu file HTML, tanpa server): dokumen, chat, eksperimen, dan deployment tersimpan di browser pengunjung saja — tidak tersinkron, hilang kalau storage browser dibersihkan. Versi Space-nya (fullstack) menyimpan data di server.
- Jawaban agen di versi live disusun **ekstraktif** dari chunk yang ter-retrieve — retrieval TF-IDF dan sitasinya sama, tapi tidak ada LLM server yang menulis ulang jawabannya jadi kalimat utuh.
- Retrieval memakai TF-IDF, bukan embedding vector / vector DB.
- Endpoint API (`/ask`, `/predict`, dll.) disimulasikan di browser — **bukan backend FastAPI sungguhan**.
- FastAPI, PyTorch/TensorFlow, LangChain, dan GPU/CUDA **tidak diklaim** sebagai proficiency — modul yang menyentuh konsep itu adalah modul prototipe, bukan pengalaman produksi.
- Data knowledge base adalah konten sample, bukan data perusahaan nyata.
- Pengalaman formal AI/ML 1–2 tahun **belum ada** — saya baru membangun AI/ML sejak Nov–Des 2026.

## Verifikasi yang sudah dijalankan (24 Des 2026)

- Live site diverifikasi langsung pukul 17.58 WIB: aplikasi penuh tampil (bukan 404), logo HAMANA + badge "AI PLATFORM · LIVE", judul "Pusat Kendali" bersih tanpa tumpang tindih, hero 3D aktif (FPS bergerak), semua 22 modul tampil di sidebar.
- Probe modul: agen menjawab dengan sitasi; ML Lab melatih dan menyimpan eksperimen (Pusat Kendali menampilkan Eksperimen 1, best accuracy 76,3%); tema terang Solar tampil dan terbaca.
- Audit: 0 console error, mobile overflow 0.
- Perbaikan header 24 Des 2026: "AI PLATFORM · LIVE" yang sempat bertumpuk dengan judul "Pusat Kendali" di HP sudah diperbaiki di akar masalahnya (shared header semua modul).

## Tentang saya

Yuni Agung Saputra — S1 Agroteknologi, Universitas Muhammadiyah Purwokerto, lulus Jan 2026. Proyek AI Nov–Des 2026: Hamana AI Platform, TriagePilot, GlanceMail, PanenAI, Mercor Capstone. Pengguna AI reguler sejak 2024. LinkedIn: https://www.linkedin.com/in/yuni-agung-saputra
