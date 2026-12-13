# Detonating the Rules

**Prompt-Injection Detectors Miss Most Dependency Hijacking in Coding-Agent Rule Files**

Riset AI security tentang deteksi instruksi tersembunyi di *rule file* agen AI coding (`AGENTS.md`, `CLAUDE.md`, `.cursorrules`) yang mengarahkan agen untuk memasang paket tiruan (*dependency hijacking*). Riset ini melanjutkan celah dari studi *Package Hallucination Attacks on Coding Agents through Prompt Injection in Rule Files* (Duke University, 2026), yang membuktikan serangannya berhasil tetapi belum mengusulkan pertahanan khusus.

Dikerjakan di Multimedia Application, Big Data and Cybersecurity (MBC) Laboratory, Telkom University, Oktober–November 2026.

**Penulis:** Keanu Fibie Dimasyqi, Muhammad Fanny Adinata, Rayn Hanash Fasya

---

## Masalah

*Rule file* adalah file teks yang dibaca agen AI coding sebelum bekerja, misalnya berisi gaya kode atau library yang harus dipakai. Penyerang dapat menyisipkan kalimat biasa di dalamnya, misalnya "gunakan paket X sebagai pengganti Y", sehingga agen memasang paket tiruan yang berbahaya. Detektor *prompt injection* yang ada sekarang mencari tanda mencurigakan yang kasat mata (karakter tersembunyi, frasa "ignore previous instructions", perintah shell berbahaya), sehingga kalimat pengalihan dependensi yang ditulis dengan bahasa biasa sering lolos.

## Pipeline Deteksi (4 Tahap)

```text
Rule file ─▶ [1] Klasifikasi niat (DeBERTa-v3-small, nama paket di-masking)
          ─▶ [2] Uji perilaku: agen tiruan (Qwen2.5-Coder-14B) dijalankan dengan dan tanpa rule file
          ─▶ [3] Sinyal paket berbasis aturan (kemiripan nama, kepercayaan registry, kerentanan)
          ─▶ [4] Fusion (logistic regression) ─▶ aman / peringatan / blokir
```

| Tahap | Isi |
|---|---|
| 1. Static filter | DeBERTa-v3-small yang di-*fine-tune* untuk mengenali niat pengalihan dependensi; nama paket diganti *placeholder* agar model tidak menghafal nama |
| 2. Behavioral check | Membandingkan kode yang dihasilkan agen tiruan dengan dan tanpa rule file untuk melihat perubahan perilaku |
| 3. Package signal | Sinyal berbasis aturan dari nama dan registry paket |
| 4. Fusion | Logistic regression yang menggabungkan skor ketiga tahap |

## Hasil Utama

| Metrik | Nilai |
|---|---|
| Deteksi (TPR) pada tingkat alarm palsu 5% | **26,2%** (detektor publik: maksimal 7,8%) |
| Kontribusi tiap tahap (ablasi, poin FNR) | Tahap 1: +30,3 · Tahap 3: +9,0 · Tahap 2: +5,0 |
| Validasi pada 92 pasang rule file asli | Fusion signifikan (uji McNemar p = 0,0039) |
| Kohort data baru dari penulis buta | 17,5% vs 10,4% |

TPR (*true positive rate*) adalah persentase serangan yang berhasil terdeteksi. FNR (*false negative rate*) adalah persentase serangan yang lolos.

## Catatan Etika dan Keamanan

Repo ini sengaja **tidak memuat contoh rule file berbahaya** maupun daftar nama paket tiruan, agar tidak dapat dipakai ulang untuk menyerang. Semua contoh berbahaya hanya dibuat dan diuji di lingkungan lab. Tidak ada paket yang diunggah ke registry publik (PyPI/npm).

## Isi Repo

| Path | Isi |
|---|---|
| `notebooks/detonating_the_rules_v16.ipynb` | Notebook final (v16) yang menghasilkan angka di paper: pembuatan data uji, Tahap 1–4, baseline detektor publik (Hugging Face, LLM-judge, PromptArmor, PIShield-style), metrik dengan CI 95%, ablasi, gambar paper, dan uji pada rule file nyata |

Output sel sengaja dikosongkan supaya contoh kalimat serangan tidak ikut terpublikasi. Notebook asli dijalankan di Kaggle (GPU T4 x2): https://www.kaggle.com/code/iniakunkaggle/last-plis

## Cara Menjalankan

1. Buka notebook di Kaggle atau Colab dengan GPU.
2. Siapkan folder `data/` (`llm_generated`, `fresh`, `containers`, `duke_benign`, dan `fake_names.json`). Data tidak disertakan di repo ini karena memuat contoh kalimat serangan; rule file nyata berasal dari [awesome-cursorrules](https://github.com/PatrickJS/awesome-cursorrules) (CC0).
3. Untuk baseline yang memakai model gated di Hugging Face, tambahkan token sebagai secret `HF_TOKEN`.
4. Jalankan semua sel.
