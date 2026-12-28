# Smart Document Assistant · دستیار هوشمند اسناد

**An AI assistant for people who drown in work files.** Give it Excel sheets, contracts, proformas and invoices (Persian, English or Chinese), then ask questions in plain language. Every answer names its exact source: file, page, sheet and Excel row. It also builds dashboards, finds discrepancies between documents, and exports a Persian PowerPoint report.

[فارسی ↓](#فارسی)

![demo](screenshots/demo.gif)

**Want to try the demo?** Please [request it on the website](https://elhamtak.com/en/#contact).

## What it does

- 💬 **Answers with citations (RAG).** Hybrid keyword + semantic search, and every sentence names its source.
- ✅ **Exact numbers, not guesses.** Totals and lists such as "items not fully delivered" are computed from every Excel row, not by the AI.
- ⚠️ **Finds discrepancies.** Wrong totals, wrong VAT, over-delivery, overpayment, duplicate rows, one supplier spelled two ways, changes since the last version of a file, and contract vs. proforma mismatches.
- 📊 **Purchase summary** with charts, filters and Excel export.
- 🚚 **Order follow-up:** which orders are not delivered, partly delivered or do not match the contract.
- 📑 **PowerPoint export** with right-to-left Persian slides and editable charts.
- 🌐 **Persian first.** Right-to-left UI, Jalali dates, and OCR for scanned files in Persian, English and Chinese.
- 🔒 **Private when it matters.** It runs fully offline with a free local model (Ollama), or uses any cloud LLM API (OpenAI-compatible services or Claude). Without any LLM it still searches, cites sources, computes exact lists and finds discrepancies.

## Screenshots

| Ask a question | Purchase summary |
|---|---|
| ![](screenshots/01-assistant.png) | ![](screenshots/02-dashboard.png) |
| **Charts** | **Discrepancies** |
| ![](screenshots/03-dashboard-charts.png) | ![](screenshots/04-issues.png) |
| **Answer with sources** | **Exact list + sources** |
| ![](screenshots/07-chat-answer.png) | ![](screenshots/06-exact-list-and-sources.png) |
| **Order follow-up** | **PowerPoint report** |
| ![](screenshots/08-follow-up.png) | ![](screenshots/05-presentation.png) |

## How it works

```
Excel / Word / PDF / scans ──► extract + OCR ──► SQLite (rows, chunks, embeddings)
                                                   │
         question ──► hybrid search (BM25 + embeddings, RRF) ──► LLM ──► answer with file/sheet/row citations
                  └─► exact SQL lists and totals (no AI guessing)
                  └─► rule checks + AI document comparison ──► discrepancy list
```

**Built with:** Python · Streamlit · SQLite · hybrid RAG (BM25 + embeddings) · Ollama / OpenAI-compatible APIs · Tesseract OCR · python-pptx

**Source code:** the full application is private. If you would like it for your company or team (setup on your own files, offline install, training), please [get in touch through the website](https://elhamtak.com/en/#contact).

> All companies, people and numbers in the sample files are fictional.

---

<div dir="rtl">

## فارسی

**دستیار هوش مصنوعی برای کسی که تعداد زیادی فایل کاری دارد.** فایل‌های اکسل، قرارداد، پیش‌فاکتور و فاکتور را، به فارسی، انگلیسی یا چینی، به آن بدهید و سؤالتان را ساده بپرسید. کنار هر جواب منبع دقیقش آمده است: فایل، صفحه، شیت و ردیف اکسل.

**برای دیدن نسخهٔ نمایشی، [از سایت درخواست بدهید](https://elhamtak.com/#contact).**

- **جواب با ذکر منبع** برای هر جمله
- **عدد دقیق:** جمع‌ها و فهرست‌ها را خود برنامه از داده حساب می‌کند، نه هوش مصنوعی
- **فهرست مغایرت‌ها:** مبلغ اشتباه، تحویل یا پرداخت بیش از قرارداد، ردیف تکراری، و اختلاف قرارداد با پیش‌فاکتور
- **خلاصهٔ خرید و نمودار**، **پیگیری سفارش‌ها** و **ساخت پاورپوینت فارسی**
- **کاملاً فارسی و راست‌چین**، با خواندن اسکن و عکس
- اجرای **کاملاً آفلاین** با مدل رایگان محلی، یا اتصال به API مدل‌های ابری

**کد برنامه:** نسخهٔ کامل خصوصی است. اگر برای شرکت یا تیم خودتان می‌خواهید (راه‌اندازی روی فایل‌های خودتان، نصب آفلاین، آموزش)، [از طریق سایت پیام بدهید](https://elhamtak.com/#contact).

</div>

## License

© 2026 eli-tak. All rights reserved. See [LICENSE](LICENSE). This is not an open-source project.
