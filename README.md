# Asa Phishing Triage System (Tugas 6 - NF Academy)
---
Sistem deteksi dan manajemen ancaman phising otomatis berbasis AI menggunakan **n8n** dan model **Llama 3.3 (Groq)**.

## 🚀 Fitur Utama
- **Allowlist Domain:** Penyaringan otomatis untuk pengirim terpercaya guna meningkatkan efisiensi sistem.
- **AI Risk Analysis:** Analisis mendalam terhadap konten email untuk mendeteksi pola phising (urgensi, link palsu, ancaman).
- **Automated Labeling:** Pemberian label "Phishing" secara otomatis pada Gmail untuk email berisiko tinggi (>6).
- **Human-in-the-Loop:** Sistem hanya memberikan peringatan dan label tanpa menghapus email, memastikan kendali penuh tetap di tangan pengguna.

## 🛠️ Tech Stack
- **n8n** (Otomasi Workflow)
- **Groq API** (Llama 3.3 Model)
- **Gmail API** (Pemicu & Pelabelan Pesan)
- **Telegram Bot API** (Notifikasi Tinjauan)
- **JavaScript** (Ekstraksi Skor Risiko)

## 📝 Alur Kerja
1. **Gmail Trigger** mendeteksi email masuk.
2. **Check Allowlist** memisahkan email domain resmi.
3. Email mencurigakan dianalisis oleh **Groq AI** untuk mendapatkan skor risiko.
4. Jika **Skor > 6**, email otomatis diberi label **"Phishing"** di Gmail.
5. Jika **Skor <= 6**, detail email dikirim ke **Telegram** untuk ditinjau manual.
---
