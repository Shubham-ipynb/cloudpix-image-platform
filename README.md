# CloudPix — Browser-Side Image & PDF Platform

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?logo=flask&logoColor=white)
![WebAssembly](https://img.shields.io/badge/WebAssembly-654FF0?logo=webassembly&logoColor=white)
![AWS S3](https://img.shields.io/badge/AWS-S3-569A31?logo=amazons3&logoColor=white)
![Tools](https://img.shields.io/badge/tools-48-F58220)
![Status](https://img.shields.io/badge/status-live%20in%20production-16A34A)

A production web platform with **48 image, PDF and data tools that run entirely in the visitor's
browser** — no upload, no login, no file ever leaving the device — plus an authenticated workspace
that hosts image sets on S3 and exports marketplace-ready link sheets.

Product-owned and operated by me; built with **Monu Saini**, who owns the server-side codebase.

> **About the screenshots.** This repository is a design write-up, not the source. The screens below
> are the real interface rendered against **invented demo data** — fictional brands, fictional users,
> fictional file names. No employer data, no client data, no credentials and **no application source
> code (server-side or browser-side)** are published here.

---

## The problem

A creative team preparing marketplace listings does the same dull work hundreds of times a day:
compress a hero image under a size cap, convert HEIC from a photographer's iPhone, crop to a
marketplace's exact aspect ratio, merge a spec sheet into one PDF, strip a background.

The free tools that do this on the open web all share one property that makes them unusable here:
**you upload the file to someone else's server.** For unreleased product photography under NDA, that
is not a workflow problem, it is a confidentiality problem.

## The approach

**Do the work in the browser.** Every tool is client-side — WebAssembly and Canvas, not a server
round trip. The file is opened, processed and saved back without ever being transmitted.

That inverts the usual economics. There is no per-file compute cost, so the tools can be free and
unauthenticated; there is no uploaded-file store, so there is nothing to breach; and the tool is
faster than a hosted one because there is no upload wait.

The **server only appears when you actually want persistence** — a signed-in workspace that keeps
image sets, hosts them on S3 behind stable URLs, and exports link sheets in the shape each
marketplace's bulk-upload template expects.

---

## Architecture

```mermaid
flowchart TB
    subgraph Browser["Visitor's browser — no account needed"]
        FILE["Local file"] --> WASM["WASM + Canvas pipeline<br/>48 tools"]
        WASM --> SAVE["Save back to disk"]
    end
    WASM -. "never transmitted" .-x SRV
    subgraph Server["Authenticated workspace — opt in"]
        SRV["Flask application"] --> AUTH["Auth<br/>password + TOTP, admin re-auth"]
        SRV --> SETS[("Image sets<br/>metadata in SQLite")]
        SETS --> S3[("S3 object store<br/>stable public URLs")]
        S3 --> EXP["Link-sheet exporters<br/>per-marketplace templates"]
        SRV --> QUOTA["Per-user quota<br/>+ usage analytics"]
    end
    SRV --> HEALTH["/healthz → app · detail · s3"]
```

### Why the split matters

| | Browser tools | Workspace |
|---|---|---|
| **Account** | none | required |
| **File leaves device** | never | only when you choose to host it |
| **Compute cost** | zero to run | storage only |
| **Failure mode** | a tab crash | a service incident |

Keeping these two halves genuinely separate — rather than "client-side but we also log the file" —
is what lets the privacy claim on the landing page be literally true rather than marketing.

---

## The interface

### Landing
The claim the whole product rests on, stated plainly: your files never leave your device.

![Landing](docs/home.png)

### The tool catalogue
48 tools, filterable by photos / PDFs / pages, searchable. Each one runs locally.

![Tools](docs/tools.png)

### Tools in use
Compression with a target size, and assembling many images into one ordered PDF — both entirely
client-side.

![Compress](docs/tools_compress.png)
![Images to PDF](docs/tools_img-pdf.png)

### Authenticated workspace
Hosted image sets with quota, marketplace mode and per-set product counts — the part that does need
a server.

![Workspace](docs/dashboard.png)
![Set detail](docs/set_detail.png)
![Upload](docs/upload.png)

### Administration
Users with their own quotas and usage, and the upload ledger across the estate.

![Users](docs/admin_users.png)
![Uploads](docs/admin_uploads.png)

### Why it exists
The product rationale, stated for the people who have to trust it.

![About](docs/about.png)

---

## Engineering decisions

| Decision | Why |
|---|---|
| **Client-side processing as the default** | Removes the confidentiality objection entirely, removes per-file compute cost, and removes upload latency. The constraint turned out to be the feature. |
| **No login for the tools** | Auth on a tool that never sees your file is friction with no security benefit. |
| **S3 for hosted sets, SQLite for metadata** | Blobs belong in object storage; a few thousand rows of metadata do not need a database server. |
| **Per-marketplace exporters** | Each marketplace wants a different column layout for bulk image upload. Doing that by hand is where the errors were. |
| **TOTP plus re-authentication for admin actions** | A long-lived admin session is the real risk on an internal tool. Sensitive actions ask again. |
| **A real health endpoint** | `/healthz` reports the app, its detail store and S3 independently, so "the site is down" can be diagnosed without SSH. |

## Stack

**Python** · **Flask** · **gunicorn** · **pm2** · **nginx** · **SQLite** · **AWS S3** ·
**WebAssembly** · **Canvas API** · **JavaScript** · **TOTP** · **fail2ban** · **Linux (EC2)**

**In production:** 48 browser-side tools · S3-backed workspace · TOTP-protected admin ·
health-checked deployment under pm2.

---

*Design write-up only. No source code — server-side or browser-side — credentials, employer data or
client data are published here. Every name and file shown is invented. The production deployment URL
is intentionally not published: it is my employer's property and its address is not mine to give out.*
