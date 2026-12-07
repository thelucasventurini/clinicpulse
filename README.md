<div align="center">

<img src="docs/assets/pulsinho.png" width="112" alt="ClinicPulse mascot" />

# ClinicPulse

**Clinic management software. Free, open source, and runs on your own PC or VPS.**

Scheduling with deposits, front desk with cash register, medical records with a 3D body map, AI-assisted WhatsApp, finance, CRM, and a public clinic website, all in one place and with no monthly fee.

[![MIT License](https://img.shields.io/badge/license-MIT-22c55e?style=flat-square)](./LICENSE)
[![Node 22.13+](https://img.shields.io/badge/node-22.13%2B-3b82f6?style=flat-square&logo=node.js&logoColor=white)](https://nodejs.org)
[![React 19](https://img.shields.io/badge/react-19-4f46e5?style=flat-square&logo=react&logoColor=white)](https://react.dev)

<a href="#quick-start"><img src="https://img.shields.io/badge/Quick%20start-1f56ff?style=for-the-badge" alt="Quick start" height="44" /></a>

</div>

## About

ClinicPulse is a local-first management system for private clinics and for clinics that bill Brazil's public health system (SUS). It combines a public website that books appointments on its own, a front desk, the doctor's office, and back-office management in a single application. Data is stored in a SQLite database on your own machine.

Each team member sees only what belongs to their role: reception handles the queue, schedule, conversations, and cash register and never sees medical records; nursing does the intake; clinicians open the medical record; management sees everything.

Note for international readers: the product is built for Brazil. It uses Pix (Brazil's instant payment system), WhatsApp, and Brazilian health data standards. Each of these is explained below where it first appears.

## Quick start

Requirements: Node.js 22.13 or newer (the LTS release is recommended) and npm (included with Node).

Mac or Linux:

```bash
git clone https://github.com/thelucasventurini/clinicpulse.git
cd clinicpulse
./instalar.sh
npm start
```

Windows (PowerShell):

```powershell
git clone https://github.com/thelucasventurini/clinicpulse.git
cd clinicpulse
powershell -ExecutionPolicy Bypass -File instalar.ps1
npm start
```

Then open <http://127.0.0.1:4320/admin> and create the account for the clinic owner. Prefer Docker? See [Docker and Dokploy](#docker-and-dokploy).

Want to look around first? Open <http://127.0.0.1:4320/admin?demo> to enter a sample clinic with patients, a schedule, and three months of cash register history. You can also see the system as each role sees it: `?demo=recepcao` (reception), `?demo=enfermagem` (nursing), or `?demo=medico` (physician).

You can also install by hand:

```bash
npm ci
npm run build
npm start
```

The clinic website is served at the root (http://127.0.0.1:4320) and the admin panel at `/admin`.

## What is included

- **Clinic website and online booking:** a ready-made page with photos, services, and open time slots. Patients book on their own and pay a deposit through Pix. Occupied slots are refused.
- **Protected schedule:** day and week views, walk-in slots, blocked time, confirmation, and rescheduling through a patient link.
- **Reception and cash register:** the day's queue, check-in, Pix with a QR code generated on the spot, cash with change calculation, card payments, and a daily register split by payment method.
- **Queue and waiting-room TV:** patients are called on the reception TV with a Portuguese voice announcement, with a live waiting room and risk-based priority. The TV opens with a secret code in its link.
- **Medical records:** clinical notes with ICD-10 diagnosis codes (CID-10, 15,615 entries) and the SIGTAP procedure table (5,572 entries), problem list, exams, attachments, A4 printing, and a 3D body map.
- **WhatsApp conversations:** every clinic conversation in one place, organized by department, with an AI assistant that answers, runs intake, and hands off to staff on health topics.
- **CRM and recovery:** Kanban sales funnel, stalled quotes, missed appointments, and overdue returns with ready-made messages.
- **Finance:** money in, money left, payouts per professional, A4 receipts, and Pix charges.
- **Reports and contracts:** monthly numbers, session packages with installments, and insurance plans with spending caps.
- **SUS radar:** official DATASUS and SIGTAP data, the SUS price for each service, and month-by-month changes to the table.
- **Agency mode and API:** clone a sample clinic, API keys, and webhooks for tools such as n8n.

## Screens

| | |
| --- | --- |
| ![Daily overview](docs/raiox-hormozi.png) | ![Reception taking a Pix payment](docs/recepcao-pix.png) |
| **Daily overview:** guaranteed cash, money at risk, and the queue of what to do now. | **Reception:** Pix with an instant QR code, cash with change, and today's register. |
| ![Medical record with 3D body](docs/prontuario-3d.png) | ![Schedule](docs/agenda.png) |
| **Medical record:** problems, clinical notes, and a 3D body to mark where it hurts. | **Protected schedule:** waiting room, Pix deposit, and walk-in slots. |
| ![Conversations](docs/conversas.png) | ![Finance](docs/financeiro.png) |
| **Conversations:** the clinic's WhatsApp by department, with AI. | **Finance:** received, monthly surplus, and payouts. |
| ![CRM](docs/crm-kanban.png) | ![Clinic website](docs/landing.png) |
| **CRM Kanban:** from website lead to loyal patient. | **Clinic website:** books on its own, with a Pix deposit. |
| ![Reports](docs/relatorios.png) | ![Reception TV](docs/modo-tv.png) |
| **Reports:** appointments, no-shows, and monthly revenue. | **Reception TV:** calls the patient by voice. |

## Reception and cash register

The receptionist takes payment straight from the day's queue, under Appointments. Every patient with an open balance has a Receive button already filled with the amount due (the price minus the website deposit).

| Method | How it works |
| --- | --- |
| **Pix** | ClinicPulse generates the QR code and the copy-and-paste code instantly, using the clinic's Pix key and the exact amount. The patient pays, the money lands directly in the clinic's account, and reception confirms with "Pix received, confirm". If the patient pays the key without the QR code, just choose Pix and confirm. |
| **Cash** | Enter how much the patient handed over and ClinicPulse shows the change. |
| **Debit or credit** | Once the card machine approves it, confirm. |

Next to the queue is Today's register: the day's total and how much came in by cash, Pix, debit, and credit. Cash is what should be in the drawer at the end of the day. Reports, expenses, and payouts stay with management.

The clinic's Pix key is set by management in the Site Studio. Without it, the QR button tells you what is missing.

## Tech stack

- **Interface:** React 19, TypeScript, Vite, three.js (3D body), and lucide-react.
- **Server:** Node.js, Express 5, and ES modules.
- **Storage:** local SQLite (`node:sqlite`), with tables created and migrated by the server itself.
- **Integrations:** Pix (EMV QR standard), WhatsApp, AI providers using your own keys, DATASUS and SIGTAP data, webhooks, and a v1 API.

## Docker and Dokploy

The repository includes a `Dockerfile`.

```bash
docker build -t clinicpulse .
docker run -d --name clinicpulse --restart unless-stopped -p 4320:4320 -v clinicpulse-data:/app/data clinicpulse
```

Open <http://127.0.0.1:4320/admin>. To stop and start it again, use `docker stop clinicpulse` and `docker start clinicpulse`. Your data stays in the `clinicpulse-data` volume.

On Dokploy: create a service of type Application, choose GitHub as the source, and enter `https://github.com/thelucasventurini/clinicpulse`. Dokploy finds the `Dockerfile` on its own. Set the container port to `4320`, attach a domain with HTTPS through the platform's proxy, and add a persistent volume with destination `/app/data`.

- **`/app/data` is required.** It holds the database, the encryption key, the WhatsApp session, photos, exams, and attachments. Without the volume, everything is lost on every deploy.
- **Create your account right after deploying.** In production, the first account asks for the install code printed in the server log at startup (or the value of `PULSO_SETUP_TOKEN`).
- Back up `/app/data` before updating. To update, redeploy while keeping the same volume.

### Running on a server (VPS) with HTTPS

Put an HTTPS proxy in front: the one from Dokploy or Coolify, Caddy (`your-domain { reverse_proxy 127.0.0.1:4320 }`), or Nginx with Let's Encrypt. If the proxy runs on another machine, declare it in `PULSO_TRUST_PROXY`. With `NODE_ENV=production`, ClinicPulse turns the demo off, closes CORS, and asks for the install code.

The environment variables keep their original `PULSO_` prefix.

| Variable | Purpose |
| --- | --- |
| `PORT` / `HOST` | Port (default `4320`) and address (default `127.0.0.1`; in Docker, `0.0.0.0`). |
| `NODE_ENV=production` | Production mode: no demo, closed CORS, and install code required. |
| `PULSO_SETUP_TOKEN` | Fixed install code (otherwise a random one is printed in the log). |
| `PULSO_PUBLIC_URL` | The clinic's public address (for example `https://clinic.example.com`). It is used in confirmation, intake, and Pix links. Without it, ClinicPulse uses the address the team used to open the panel. |
| `PULSO_TRUST_PROXY` | Trusted reverse proxy (for example `1`, `loopback`, `10.0.0.0/8`). |
| `PULSO_DEMO=1` or `0` | Turns the demo clinic on or off. |

### Development

In one terminal, run the server:

```bash
npm start
```

In another, run Vite:

```bash
npm run dev
```

## First login

The first time you open the panel, ClinicPulse asks for the clinic owner's account and then walks you through setup step by step:

1. **Clinic:** name, specialty, WhatsApp number, and address.
2. **Hours:** days and times of service.
3. **Team:** whether you also see patients and who else does.
4. **Services:** what the clinic offers and its prices.
5. **Payment:** Pix key and whether to charge a deposit when booking.

You can skip steps and come back later. Reception, nursing, and clinicians sign in with the access that management gives each of them.

### Forgot the password?

On the computer or server where ClinicPulse runs, from the project folder:

```bash
node scripts/usuario.mjs --email you@clinic.com --senha 'NewStrongPassword!2026'
```

With Docker: `docker exec -it clinicpulse node scripts/usuario.mjs --email you@clinic.com --senha '...'`. The `--senha` flag is the password ("senha" is Portuguese for password).

## Available commands

| Command | Use |
| --- | --- |
| `npm run dev` | Starts the Vite interface for development. |
| `npm run build` | Builds the production interface into `dist/`. |
| `npm run typecheck` | Checks TypeScript types without emitting files. |
| `npm start` | Starts the Express server and serves the application. |
| `npm test` | Runs the test suite: Pix, schedule, queue, reception and register, medical records, SUS, AI, and security. |

## Project structure

```text
server/ API, SQLite, business rules, and integrations
server/fila.mjs Daily queue, reception, register, exams, and tasks
server/pix.mjs Pix EMV payload, CRC16, and QR code
server/datasus.mjs DATASUS and SIGTAP data and monthly differences
server/whatsapp.mjs WhatsApp and conversations
server/ai.mjs AI for conversations and the doctor's office
src/ React application and screens
public/anatomia/ 3D body model
scripts/ Tests and utilities (users, sample data)
docs/ Documentation and screenshots
data/ Local database, keys, and files (never committed to git)
```

## Data and security

- The clinic's database and files live in `data/`. Back that folder up before updating or migrating.
- **Never publish or commit `data/`, SQLite databases, keys, tokens, or WhatsApp sessions, and keep them out of packages and screenshots.** Losing the local key makes already-encrypted secrets unreadable.
- Reception never receives clinical data: the server strips the medical record before responding, not just the screen.
- Passwords use scrypt, sessions are HttpOnly, and there is brute-force and CSRF protection, closed CORS, webhooks that cannot reach the internal network, and limited API keys.
- The database is **not fully encrypted** (only passwords, keys, and tokens are). Use an encrypted disk on the server (FileVault, BitLocker, LUKS, or your provider's encrypted volume) and encrypted backups.

## Privacy and legal (LGPD)

LGPD (Lei Geral de Proteção de Dados) is Brazil's data protection law, similar in spirit to GDPR. Health data is sensitive data under LGPD, and the clinic that installs ClinicPulse is its data controller. What ClinicPulse already does for the clinic:

- **Ready-made privacy notice** for the patient, linked from booking, intake, and login. See [POLITICA-DE-PRIVACIDADE.md](./POLITICA-DE-PRIVACIDADE.md) and replace the bracketed fields with your clinic's details.
- **[Terms of use](./TERMOS-DE-USO.md)** for the software.
- **Copy of the data (art. 18):** on the patient record, management clicks Download data and receives a file with registration, visits, medical record, exams, payments, and conversations.
- **Leaving the registry:** Remove on the patient record. Patients who were already seen are archived (they disappear from lists and the CRM, and the medical record is kept for 20 years, as Brazilian Law 13.787/2018 requires). Patients who were never seen are deleted for good.
- **Consent without a pre-checked box:** at intake the patient ticks the box themselves to confirm they read the notice.
- **Access log:** logins, exports, removals, and sensitive changes are kept in an audit log.
- **Everyone sees their own:** reception sees no medical records, the TV shows only first name and initial, and the intake link is secret.

## Documentation

- [Product overview](./docs/VISAO-DO-PRODUTO.md)
- [Modules and screens](./docs/MODULOS-E-TELAS.md)
- [Architecture and API](./docs/ARQUITETURA-E-API.md)
- [DATASUS and SUS](./docs/DATASUS-E-SUS.md)
- [Design guide](./DESIGN.md)
- [Terms of use](./TERMOS-DE-USO.md)
- [Privacy notice](./POLITICA-DE-PRIVACIDADE.md)

## Credits

- Mascot made with [Open Bot Avatar](https://github.com/DominikScholz/open-bot-avatar) (MIT).
- 3D body model: *Écorché*, licensed [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) (see `public/anatomia`).
- SIGTAP, ICD-10, and municipality tables: public data from DATASUS and IBGE.

## Support and issues

Found a bug or a problem? Open an [issue](../../issues) describing what happened and how to reproduce it. If you like the project, a star on the repository helps others find it.
