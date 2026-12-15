<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/wordmark-dark.svg">
    <img src="assets/wordmark.svg" alt="RStudio" width="520">
  </picture>
</p>

<p align="center">
  <b>One AI studio. Any AI platform. Your keys, your data.</b><br>
  <a href="https://github.com/RStudio-AI/rstudio">Repository</a> ·
  <a href="https://github.com/RStudio-AI/rstudio/blob/main/docs/en/USER-GUIDE.md">User guide</a> ·
  <a href="https://github.com/RStudio-AI/rstudio/blob/main/docs/en/DEPLOY.md">Self-host</a> ·
  <a href="#-bahasa-indonesia">Bahasa Indonesia</a>
</p>

---

## Why this exists

It started with a small frustration.

Every good AI tool lives inside its own paid container. One subscription for chat, another for images, another for video, another for slides — each one a monthly bill, each one locked to a single provider, each one keeping your work on someone else's server. Meanwhile the same models are available through **APIs**, billed only for what you actually use, from many platforms at once.

So we built the missing piece: **one studio in the browser that talks to any AI platform through its API.**

- 🔑 **Bring your own key.** OpenAI, Google Gemini, Anthropic Claude, OpenRouter, Groq, DeepSeek, Mistral, local models through Ollama or LM Studio, or any OpenAI-compatible gateway. Mix them freely.
- 💸 **Pay per use, not per seat.** No subscription in between. Your cost is whatever the platform charges for the tokens you use — and RStudio shows you a running estimate.
- 🏠 **Your data stays with you.** Chats, decks, videos and assets are stored in your own browser. Nothing is uploaded to us; there is no "us" server at all.
- 📄 **One file, no install.** The whole app is a single `index.html`. Open it, or host it on your own VPS in one command.

## What's inside

| Tool | What it does |
|---|---|
| 💬 **Chat** | Clean Markdown answers, math (KaTeX), Excel & SQL helpers, file attachments, image generation |
| 🎬 **Video** | Describe it → get an MP4. Text-and-motion videos rendered in the browser, or cinematic clips through video APIs, with music, narration, your own assets and logo |
| 📊 **Slide** | Brief or data → a real PowerPoint deck with native, editable charts and speaker notes |

## Where your data lives

| What | Where |
|---|---|
| API keys & settings | Your browser (`localStorage`) |
| Chat history, decks, video list, usage | Your browser (`localStorage`) |
| Video files & uploaded assets | Your browser (`IndexedDB`) |
| Your prompts | Sent **directly** from your browser to the AI platform you chose — never through a middleman |

The server that hosts RStudio only delivers one static file. It never sees your keys or your content.

## Get started

```bash
git clone https://github.com/RStudio-AI/rstudio.git
cd rstudio/deploy && docker compose up -d   # → http://your-server:8080
```

Or just download `index.html` and open it in Chrome, Edge or Brave.

---

## 🇮🇩 Bahasa Indonesia

### Kenapa RStudio dibuat

Berawal dari keresahan kecil: setiap alat AI yang bagus hidup di "kontainer" berbayarnya sendiri. Langganan untuk chat, langganan lain untuk gambar, video, dan slide — tagihan bulanan masing-masing, terkunci di satu penyedia, dan pekerjaanmu tersimpan di server orang lain. Padahal model yang sama tersedia lewat **API**, dibayar sesuai pemakaian, dari banyak platform sekaligus.

Jadi kami membuat bagian yang hilang: **satu studio di browser yang terhubung ke platform AI mana pun lewat API.**

- 🔑 **Pakai API key sendiri** — OpenAI, Gemini, Claude, OpenRouter, Groq, DeepSeek, Mistral, model lokal (Ollama/LM Studio), atau gateway OpenAI-compatible. Bebas dicampur.
- 💸 **Bayar per pemakaian, bukan per langganan** — biaya hanya dari platform AI, dengan estimasi biaya langsung di aplikasi.
- 🏠 **Data tetap milikmu** — chat, deck, video, dan asset tersimpan di browser sendiri. Tidak ada server kami di tengah.
- 📄 **Satu file, tanpa instalasi** — buka `index.html`, atau pasang di VPS sendiri dengan satu perintah.

### Di mana data tersimpan?

Semua di **browser pengguna**: pengaturan & API key serta riwayat di `localStorage`, file video & asset di `IndexedDB`. Permintaan AI dikirim langsung dari browser ke platform yang kamu pilih. Server yang meng-host RStudio hanya mengirim satu file statis.

[Repositori](https://github.com/RStudio-AI/rstudio) · [Panduan pengguna](https://github.com/RStudio-AI/rstudio/blob/main/docs/PANDUAN-PENGGUNA.md) · [Pasang di VPS](https://github.com/RStudio-AI/rstudio/blob/main/docs/DEPLOY-VPS.md)

---

<sub>Independent project. Not affiliated with Posit PBC or the RStudio IDE for the R language.</sub>
