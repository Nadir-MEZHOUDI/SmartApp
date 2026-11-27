# SmartApp — Apps & Work

Every product, platform and library built under the SmartApp name, grouped by field.
All public links were checked on 2026-11-27.

**Status:** 🟢 Live · 📦 Download available · 🔒 Private (contact for a demo) · 🧪 In development · 🗄️ Archived

---

## 🏥 Pharmacy & healthcare

The core of SmartApp. Built by a pharmacist, for pharmacies: CHIFA / CNAS / CASNOS insurance, stock, prescriptions and the realities of the counter.

| App | What it does | Stack | Status | Links |
| --- | --- | --- | --- | --- |
| **SmartCHIFA** (CHIFA.Pro) | Reads the pharmacy's existing CHIFA software: invoices, bordereaux, rejections, chronic patients, analytics. Includes a phone app that shows the pharmacy's data live through the SmartCHIFA gateway. | .NET 10, WinForms + DevExpress, LinqToDB, PostgreSQL, Blazor PWA, SignalR gateway | 🟢 📦 | [Website](https://smartchifa.smartappdz.org) · [Phone app](https://chifa-gateway.smartappdz.org/login) · [Download](https://nadirsmartapp.blob.core.windows.net/chifa-pro/CHIFA.Pro-win-Setup.exe) · [Source](https://github.com/Nadir-MEZHOUDI/CHIFA-Pro) |
| **SmartPharm** | Full pharmacy management: point of sale, stock with lots and expiry dates, purchasing, CHIFA / CNAS / CASNOS workflows. WPF POS, Blazor web workspace and a CLI on one shared core. | .NET 10, WPF, DevExpress, Blazor Server, PostgreSQL, Velopack | 🟢 📦 | [Website](https://www.smartpharm.cc) · [Download](https://nadirsmartapp.blob.core.windows.net/smart-pharm/SmartPharm-win-Setup.exe) |
| **SmartPharm Platform** | Multi-tenant SaaS layer for SmartPharm: tenant provisioning, subscriptions, payments, admin portal. | .NET 10, Blazor Server, EF Core 10, PostgreSQL, Docker | 🟢 | [Website](https://www.smartpharm.cc) |
| **SmartPharm DrugSafety** | Curated drug-safety knowledge base. A curator app publishes signed "Safety Editions" that pharmacies use offline. | .NET 10, Blazor Server, EF Core, PostgreSQL, SQLite bundle | 🟢 | [Curator](https://drugsafety.smartpharm.cc) |
| **SmartApp CardReader** | Reads Algerian CHIFA health cards over PC/SC and passes card data to pharmacy software. Also shipped as a NuGet library. | .NET 10, WPF, PC/SC, Velopack | 📦 | [Download](https://nadirsmartapp.blob.core.windows.net/smart-reader/SmartAppCardReader-win-Setup.exe) |
| **CHIFA.Edit** | Arabic-first editing and printing of health-insurance invoices. | .NET 10, WPF, PostgreSQL | 📦 | [Download](https://nadirsmartapp.blob.core.windows.net/chifa-edit/CHIFA.Edit-win-Setup.exe) |
| **CHIFA.Server** | gRPC server component of the CHIFA desktop ecosystem. | .NET, WPF, gRPC | 📦 | [Download](https://nadirsmartapp.blob.core.windows.net/chifa-server/CHIFA.Server-win-Setup.exe) |
| **Pharma Calc** | Pharmacist's calculator: margins, bonuses, dosage and conversions. Rated 5.0★ on Google Play, 1K+ installs. | .NET MAUI 10, Android | 🟢 | [Google Play](https://play.google.com/store/apps/details?id=com.samrtapp.pharma.calc) |
| **OrdoMill** | Prescription manager: prescriptions, patients, doctors, invoicing and CNAS insurance files. | .NET 10, WPF, MVVM Toolkit, EF Core 10 | 🔒 | [Source](https://github.com/Nadir-MEZHOUDI/OrdoMill) |
| **Abo** | Blood-group records for clinics and labs: patient archive, ABO/Rh statistics, batch printing of blood-group cards. | .NET 10, WPF, SQLite | 📦 | [Download](https://nadirsmartapp.blob.core.windows.net/abo/Abo-win-Setup.exe) |
| **PharmAssist** | AI assistant that sits beside pharmacy software and automates screen workflows. | .NET, WPF, BlazorWebView, OpenAI | 🧪 | — |
| **CHIFA.Fixs** | Repair and maintenance utilities for CHIFA installations. | .NET 10, WPF | 🔒 | — |

## 🏢 Business & commerce

| App | What it does | Stack | Status | Links |
| --- | --- | --- | --- | --- |
| **StoreDz** | E-commerce platform for the Algerian market, with cash-on-delivery checkout and server-side conversion tracking. | .NET 10, Blazor Web App, SQL Server, Azure Blob, Meta CAPI | 🟢 | [storedz.shop](https://storedz.shop) |
| **StoreDz Radar** | Daily scan of winning products in Algeria: collects ads, scores products with AI and sends a Telegram digest. | .NET 10, Blazor Server, EF Core 10, PostgreSQL | 🟢 | [radar.storedz.shop](https://radar.storedz.shop) |
| **StoreDz Mobile** | Android app for the StoreDz shop. | .NET MAUI 10 | 🧪 | — |
| **Tabsier** | Trilingual online bookstore for the Tabsier publishing house, replacing its WooCommerce site. | .NET 10, Blazor Web App, Tailwind 4, PostgreSQL | 🧪 | [Current site](https://dz.tabsier.center) |
| **HH Ascenseurs** | Trilingual corporate website for an Algerian elevator company. Server-rendered, no JavaScript, five themes. | .NET 10, Blazor SSR, Tailwind 4, nginx | 🟢 | [hha-dz.org](https://www.hha-dz.org) |
| **EPH contracts & payroll** | Two desktop tools for a public hospital: one generates full procurement contract files from Word templates, the other turns payroll spreadsheets into a database. | .NET 10, WPF, OpenXml, ClosedXML, QuestPDF, PostgreSQL | 🔒 | — |
| **Nebras** | School management desktop app. | .NET 10, WPF, EF Core, SQLite | 🧪 | — |

## 📚 Arabic publishing & knowledge

| App | What it does | Stack | Status | Links |
| --- | --- | --- | --- | --- |
| **A3lam** | Arabic encyclopedia of scholars, books, schools and quotations, with an AI research assistant. | ASP.NET Core 10, Blazor Server, PostgreSQL, SignalR | 🟢 | [a3lam.me](https://www.a3lam.me) |
| **Modawana** | Publishing platform for Arabic writers, with PDF and Word export. | .NET 10, Blazor Web App, PostgreSQL, QuestPDF, OpenXml | 🟢 | [modawana.org](https://www.modawana.org) |
| **AlMahmoud** | Documented biography of Sheikh Al-Mahmoud: isnad and ijaza archives, moderated admin panel. | .NET 10, Blazor Web App, PostgreSQL | 🟢 | [al-mahmoud.net](https://www.al-mahmoud.net) |
| **AlSoque** | Biographies, history and heritage of the Āl Sūq scholarly lineage, with public contributions. | .NET 10, Blazor Server, EF Core 10, PostgreSQL | 🟢 | [alsoque.net](https://www.alsoque.net) |
| **Midad** | Records and organizes scholarly questions and answers. | .NET 10, Blazor Server, PostgreSQL | 🧪 | — |
| **YaBunay** | Children's stories in classical Arabic, with accounts and reading progress. | .NET 10, Blazor Web App, PWA, PostgreSQL | 🧪 | — |

## 🧰 Developer platform & libraries

The shared building blocks every SmartApp product runs on.

| Project | What it does | Stack | Status | Links |
| --- | --- | --- | --- | --- |
| **SmartApp.Telemetry** | Self-hosted usage analytics and crash reporting for .NET apps, with a NuGet SDK and Blazor dashboard. MIT licensed. | .NET 10, ASP.NET Core, Blazor, PostgreSQL | 🟢 | [Source](https://github.com/Nadir-MEZHOUDI/SmartApp.Telemetry) · [NuGet](https://www.nuget.org/packages/SmartApp.Telemetry.Client) |
| **SmartApp.Licensing** | Serial numbers, signed offline licenses and annual subscriptions for desktop apps. | .NET 10, ASP.NET Core, Blazor, PostgreSQL | 🟢 | — |
| **SmartApp.Images** | SVG icon library for WPF with a source-generated, strongly typed icon catalog. | .NET 10, Roslyn source generators, WPF | 🔒 | — |
| **SmartApp.Themes** | Shared WPF themes and styles for all SmartApp desktop apps. | WPF, XAML, net6 → net10 | 🔒 | — |
| **SmartApp.Bridge** | Peer-to-peer relay between desktop installs, with a cloud peer registry. | .NET 8, Azure Functions | 🔒 | — |
| **AI-Helpers** | Claude Code skills and scripts for .NET work. | Markdown, PowerShell, Bash | 🟢 | [Source](https://github.com/Nadir-MEZHOUDI/AI-Helpers) |
| **LiveNotes** | Live lecture capture: real-time transcription, translation and summaries. | .NET 10, Blazor Server, SignalR, OpenAI, Soniox | 🧪 | — |
| **Afkar** | Captures ideas and develops them with AI help. | .NET 10, Blazor, PostgreSQL, OpenAI | 🧪 | — |
| **VS AI Extension** | AI tools inside Visual Studio. | VSIX, WPF | 🧪 | — |

## 🗄️ Earlier work

Products that shaped SmartApp but are no longer developed: **XpertPharm 5** (WinForms pharmacy suite), **Maharat** (e-learning platform with a DRM reader), **AzizCar** (car rental), the first **SmartChifa** MAUI suite, **CHIFA.Reader** (replaced by SmartApp CardReader) and **AutoUpdate** (replaced by Velopack).

---

Windows installers need Windows 10 or later (64-bit) and update themselves in the background.
For a demo of a private app, see [Contact](README.md#contact).
