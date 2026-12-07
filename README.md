<div align="center">

# ⚡ UltraStack — Zero-Trust Browser Utilities, Desktop Apps, Developer APIs & AI Datasets

**100% client-side WebAssembly tools for web font optimization, bank/broker PDF-to-Excel conversion, e-commerce shipping label cropping, native desktop utilities, developer APIs, and synthetic AI datasets.**

[![Central Hub](https://img.shields.io/badge/Hub-apps.ultrastack.org-4F46E5?style=flat-square)](https://apps.ultrastack.org)
[![Processing](https://img.shields.io/badge/Execution-100%25_Local_WASM-059669?style=flat-square)](#privacy--zero-trust-architecture)
[![Hugging Face](https://img.shields.io/badge/Hugging_Face-ayushjoshi2012-FFD21E?style=flat-square)](https://huggingface.co/ayushjoshi2012)
[![RapidAPI](https://img.shields.io/badge/RapidAPI-UltraStack_APIs-0055DA?style=flat-square)](https://rapidapi.com/team/ultrastack-ultrastack-default)

[Explore All Tools](https://apps.ultrastack.org) • [WOFF2 Font Subsetter](https://fontsubset.ultrastack.org) • [Statement2XLSX](https://statement2xlsx.ultrastack.org) • [LabelCrop](https://labelcrop.ultrastack.org) • [Hugging Face Datasets](https://huggingface.co/ayushjoshi2012) • [RapidAPI Hub](https://rapidapi.com/team/ultrastack-ultrastack-default)

</div>

---

## 📑 Table of Contents

- [Overview](#overview)
- [Core Browser Utilities](#core-browser-utilities)
  - [1. WOFF2 Font Subsetter & CSS Studio](#1-woff2-font-subsetter--css-studio)
  - [2. Bank & Broker Statement PDF to Excel](#2-bank--broker-statement-pdf-to-excel)
  - [3. E-Commerce Thermal Shipping Label Cropper](#3-e-commerce-thermal-shipping-label-cropper)
  - [4. UltraStack Desktop Suite](#4-ultrastack-desktop-suite)
- [Synthetic AI Datasets & Developer APIs](#synthetic-ai-datasets--developer-apis)
- [Developer Knowledge & Reference Hubs](#developer-knowledge--reference-hubs)
- [Privacy & Zero-Trust Architecture](#privacy--zero-trust-architecture)
- [Complete Ecosystem Index](#complete-ecosystem-index)

---

## 🧭 Overview

**UltraStack** ([apps.ultrastack.org](https://apps.ultrastack.org)) is an ecosystem of privacy-first browser utilities, lightweight desktop apps, developer microservices, synthetic code-remediation datasets, and engineering reference portals. Every browser utility executes deterministically in local memory via WebAssembly—zero server uploads and zero file retention.

---

## 🛠️ Core Browser Utilities

| Application | Primary Use Case | Engine & Execution | Direct Launch |
| :--- | :--- | :--- | :--- |
| 🚀 **UltraStack Apps Hub** | Unified launcher for web utilities focussed work (ZEN) | Static Edge Directory | [apps.ultrastack.org](https://apps.ultrastack.org) |
| 🔤 **WOFF2 Font Subsetter** | Subset `.ttf`, `.otf`, `.woff2` & variable fonts, split CSS `unicode-range`, calculate CLS `size-adjust` | HarfBuzz WASM + Web Worker | [fontsubset.ultrastack.org](https://fontsubset.ultrastack.org) |
| 📊 **Statement2XLSX** | Parse multi-page & password-protected Indian bank/broker PDF statements into `.xlsx` | Client-Side PDF.js + SheetJS | [statement2xlsx.ultrastack.org](https://statement2xlsx.ultrastack.org) |
| 📦 **LabelCrop** | Auto-detect and crop multi-page marketplace shipping PDFs into 4x6 thermal labels | Client-Side PDF Vector Cropper | [labelcrop.ultrastack.org](https://labelcrop.ultrastack.org) |

---

### 1. WOFF2 Font Subsetter & CSS Studio

**Live App:** [WOFF2 Font Subsetter & Variable Font Optimizer](https://fontsubset.ultrastack.org)

A browser-native alternative to `pyftsubset` and `FontSquirrel` powered by HarfBuzz WebAssembly (`hb-subset`) inside an isolated Web Worker.

* **Key Capabilities:**
  * Reduce `.ttf`, `.otf`, `.woff`, and `.woff2` payloads by up to 95% to improve Core Web Vitals Largest Contentful Paint (LCP).
  * Clamp variable font `fvar` axes (such as `wght` `400..700`) or freeze static instances.
  * Split multi-language fonts into per-script `.woff2` chunks (`Latin`, `Latin Extended`, `Devanagari`, `Cyrillic`, `Arabic`, `Greek`, `Vietnamese`) with matching `@font-face` `unicode-range` CSS.
  * Generate metric-matched fallback `@font-face` rules (`size-adjust`, `ascent-override`, `descent-override`) for `0.00` Cumulative Layout Shift (CLS).
* **Direct Workflow Guides:**
  * [Online WOFF2 Font Subsetter](https://fontsubset.ultrastack.org/woff2-font-subsetter-online)
  * [Reduce TTF Font File Size for Web](https://fontsubset.ultrastack.org/reduce-ttf-font-file-size-for-web)
  * [Variable Font Subsetter & Axis Clamper Online](https://fontsubset.ultrastack.org/variable-font-subsetter-online)
  * [Convert OTF to WOFF2 Subset Online](https://fontsubset.ultrastack.org/otf-to-woff2-subset-converter)
  * [CSS unicode-range Font Splitter Generator](https://fontsubset.ultrastack.org/unicode-range-font-splitter-css)
  * [Self-Host Google Fonts WOFF2 Subset](https://fontsubset.ultrastack.org/self-host-google-fonts-woff2-subset)
  * [Subset Devanagari & Hindi Web Fonts](https://fontsubset.ultrastack.org/subset-devanagari-hindi-web-font)
  * [Online pyftsubset Alternative Without Python](https://fontsubset.ultrastack.org/pyftsubset-online-alternative-no-python)

---

### 2. Bank & Broker Statement PDF to Excel

**Live App:** [Statement2XLSX — Local PDF Bank Statement to Excel Converter](https://statement2xlsx.ultrastack.org)

Designed for Indian taxpayers, chartered accountants, and equity/mutual fund investors who need structured `.xlsx` ledgers without uploading confidential financial statements to third-party servers.

* **Key Capabilities:**
  * Unlock password-protected statements locally in browser memory.
  * Extract clean date, narration, reference number, debit, credit, and closing balance columns.
  * Export multi-sheet Excel workbooks ready for tallying, tax filing, and portfolio reconciliation.
* **Supported Bank & Broker Workflows:**
  * [HDFC Bank Statement PDF to Excel Converter](https://statement2xlsx.ultrastack.org/hdfc-bank-statement-pdf-to-excel)
  * [ICICI Bank Statement PDF to Excel Converter](https://statement2xlsx.ultrastack.org/icici-bank-statement-pdf-to-excel)
  * [SBI Bank Statement PDF to Excel Converter](https://statement2xlsx.ultrastack.org/sbi-bank-statement-pdf-to-excel)
  * [Axis Bank Statement PDF to Excel Converter](https://statement2xlsx.ultrastack.org/axis-bank-statement-pdf-to-excel)
  * [Kotak Bank Statement PDF to Excel Converter](https://statement2xlsx.ultrastack.org/kotak-bank-statement-pdf-to-excel)
  * [Zerodha Statement PDF to Excel Converter](https://statement2xlsx.ultrastack.org/zerodha-statement-pdf-to-excel)
  * [Groww Statement PDF to Excel Converter](https://statement2xlsx.ultrastack.org/groww-statement-pdf-to-excel)

---

### 3. E-Commerce Thermal Shipping Label Cropper

**Live App:** [LabelCrop — Bulk 4x6 Thermal Shipping Label Cropper](https://labelcrop.ultrastack.org)

Built for Indian e-commerce sellers dispatching daily orders across marketplaces and logistics aggregators.

* **Key Capabilities:**
  * Automatically detects label bounding boxes on A4 marketplace manifests and crops them to crisp 4x6 thermal printer dimensions.
  * Processes multi-page PDF batches in seconds with zero account signup or file uploads.
* **Supported Marketplace Workflows:**
  * [Meesho Shipping Label Crop Online](https://labelcrop.ultrastack.org/meesho-label-crop-online)
  * [Flipkart Shipping Label Crop Online](https://labelcrop.ultrastack.org/flipkart-label-crop-online)
  * [Amazon Shipping Label Crop Online](https://labelcrop.ultrastack.org/amazon-shipping-label-crop-online)
  * [Shiprocket Shipping Label Crop Online](https://labelcrop.ultrastack.org/shiprocket-label-crop-online)
  * [Delhivery Shipping Label Crop Online](https://labelcrop.ultrastack.org/delhivery-label-crop-online)

---

### 4. UltraStack Desktop Suite

**Live Hub:** [UltraStack Apps & Desktop Downloads](https://apps.ultrastack.org)

* ✨ **BezelCharm:** Lightweight macOS and Windows dynamic bezel companion utility.
* ⌨️ **NotchPrompt:** Instant keyboard-driven desktop AI and prompt launcher.
* 🌳 **KeyBonsai:** Clean, tactile desktop keyboard and shortcut productivity companion.
* Available as native Windows (`.exe`) and macOS (`.dmg`) installers via [apps.ultrastack.org](https://apps.ultrastack.org).

---

## 🤖 Synthetic AI Datasets & Developer APIs

| Platform | Catalog Focus | Direct Profile |
| :--- | :--- | :--- |
| 🤗 **Hugging Face Datasets** | High-signal synthetic SFT datasets for CVE code patching diffs, agent tool-calling reasoning traces, SQL optimization diagnostics, and enterprise API migration codemods | [huggingface.co/ayushjoshi2012](https://huggingface.co/ayushjoshi2012) |
| 🔌 **RapidAPI Microservices** | Production REST APIs and developer data feeds maintained by the UltraStack engineering team | [rapidapi.com/team/ultrastack-ultrastack-default](https://rapidapi.com/team/ultrastack-ultrastack-default) |

---

## 📚 Developer Knowledge & Reference Hubs

| Reference Hub | Focus Area | Live Portal |
| :--- | :--- | :--- |
| ⚖️ **StackCompare** | Side-by-side technical comparisons of frameworks, databases, ORMs, and cloud runtimes | [stackcompare.ultrastack.org](https://stackcompare.ultrastack.org) |
| 🔧 **Deployment Fixes** | Root-cause diagnostics and verified fixes for production build, Docker, and edge deployment errors | [deployment-fixes.ultrastack.org](https://deployment-fixes.ultrastack.org) |
| ⚠️ **Deprecations** | Breaking-change migration guides and codemod examples for Node.js, Python, TypeScript, and web SDKs | [deprecations.ultrastack.org](https://deprecations.ultrastack.org) |

---

## 🔒 Privacy & Zero-Trust Architecture

All UltraStack web utilities enforce a strict client-side processing boundary:

```text
[User File (.pdf / .ttf / .woff2)]
        |
        v  (Local FileReader / ArrayBuffer — Never Transmitted)
[Browser Web Worker / WebAssembly Engine]
        |
        v  (In-Memory Processing + Content-Security-Policy Guardrails)
[Instant Local Download (.woff2 / .xlsx / .pdf / .zip)]
```

* **Zero File Uploads:** Input documents and font binaries never leave your device.
* **Strict CSP Headers:** Outbound network connections are restricted via Cloudflare edge `Content-Security-Policy` headers.
* **Volatile Memory Only:** All processed buffers are garbage-collected automatically when you close or refresh the browser tab.

---

## 🌐 Complete Ecosystem Index

* **Hub & Desktop Suite (BezelCharm, NotchPrompt, KeyBonsai):** [https://apps.ultrastack.org](https://apps.ultrastack.org)
* **Font Subsetter Studio:** [https://fontsubset.ultrastack.org](https://fontsubset.ultrastack.org)
* **Statement PDF to Excel:** [https://statement2xlsx.ultrastack.org](https://statement2xlsx.ultrastack.org)
* **Thermal Label Cropper:** [https://labelcrop.ultrastack.org](https://labelcrop.ultrastack.org)
* **Tech Stack Comparisons:** [https://stackcompare.ultrastack.org](https://stackcompare.ultrastack.org)
* **Deployment Error Fixes:** [https://deployment-fixes.ultrastack.org](https://deployment-fixes.ultrastack.org)
* **API & SDK Deprecations:** [https://deprecations.ultrastack.org](https://deprecations.ultrastack.org)
* **Hugging Face AI Datasets:** [https://huggingface.co/ayushjoshi2012](https://huggingface.co/ayushjoshi2012)
* **RapidAPI Microservices:** [https://rapidapi.com/team/ultrastack-ultrastack-default](https://rapidapi.com/team/ultrastack-ultrastack-default)
