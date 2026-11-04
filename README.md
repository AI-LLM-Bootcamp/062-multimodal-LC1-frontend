# Multimodal PDF App with LangChain 1 · Frontend

The frontend of a full-stack app that answers questions about PDFs with **text, tables and images**.

With this app you can:

- upload a PDF,
- rename it, select it, filter it and delete it,
- ask questions about it, even about its tables, charts and photos.

This repository is the **frontend** (Next.js). All the AI work happens in the **backend** (FastAPI + LangChain 1), in the repository `062-multimodal-LC1-backend`. The notebooks that explain every change are in `062-multimodal-LC1-notebooks`.

## What you need

- **Node.js** (it includes `npm`)
- The **backend running** on your computer. Follow the README of `062-multimodal-LC1-backend` first.

## Setup

```bash
cd 062-multimodal-LC1-frontend
npm install
```

### Create your .env.local file

Rename `.env.example` to `.env.local`. It has one setting: the address of the backend.

```
NEXT_PUBLIC_API_URL=http://localhost:8000
```

If your backend runs at another address, write that address here.

## Run the frontend

```bash
npm run dev
```

Open http://localhost:3000 in your browser.

## Try it

1. Click **Choose file**, select a PDF and click **Load PDF**.
2. Click **Ask** next to the PDF.
3. Write a question and click **Ask** again.

To test the multimodal part, upload the course PDF `startupai-financial-report-v2.pdf` and ask:

- "What is the product displayed in the image?" The answer is in a photo.
- "How much did the company sell in 2022?" The answer is in a bar chart.

## Project files

- `pages/index.js` - the main page
- `components/layout.js` - the title and the page layout
- `components/pdf-list.js` - the list of PDFs, the upload form and the filters
- `components/pdf.js` - one PDF: rename, select, view, delete, and ask questions
- `styles/` - the styles of each component
- `.env.example` - a model for your `.env.local` file

## Good to know

- **The first question about a PDF takes longer.** The backend reads, summarizes and describes the whole PDF. The next questions about the same PDF are much faster.
- **"Error: Could not get an answer".** Check that the backend is running, and look at the backend terminal: the error is explained there.
- **The frontend never changed for the multimodal version.** It sends `{"question": "..."}` to `/pdfs/{id}/ask` and shows the answer. The backend decides how to find that answer.
- **Never upload your .env.local file** to GitHub. The `.gitignore` already blocks it.
