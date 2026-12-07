# ClinicPulse Terms of Use

Last updated: December 5, 2026

ClinicPulse is open-source clinic management software distributed under the [MIT license](./LICENSE). It runs on the computer or server of whoever installs it. By installing or using ClinicPulse, you agree to these terms.

These terms were written for clinics operating in Brazil and refer to Brazilian law. Where they cite a Brazilian statute, the statute is named so you can look it up.

## 1. What ClinicPulse is

- Software that **the clinic** installs and operates. The maintainers do not host your installation, have no access to your database, and do not receive patient data, conversations, medical records, or keys.
- It is provided **"as is"**, with no warranty of continuous operation, commercial results, or fitness for a particular purpose (see the MIT license).
- It is **not a medical device** and does not replace clinical judgment. Risk classification, ICD-10 (CID-10) suggestions, alerts, and AI replies are decision support only; the decision always belongs to the health professional.

## 2. Who is responsible for what

The clinic that installs and operates ClinicPulse is responsible for:

- **Patient data.** Under LGPD (Brazil's General Data Protection Law, Law 13.709/2018, similar in spirit to GDPR), the clinic is the *controller* of the data it keeps in ClinicPulse. Health data is **sensitive data** (art. 11). The clinic must have a legal basis to process it, inform patients (ClinicPulse ships a ready-to-adapt [privacy notice](./POLITICA-DE-PRIVACIDADE.md)), handle requests for access, correction, and deletion, and protect the data.
- **Medical records.** Under Law 13.787/2018 and the rules of the Federal Council of Medicine (CFM), a medical record must be kept for at least 20 years. This is why ClinicPulse **archives** (rather than deletes) the record of a patient who has already been seen when the patient asks to leave.
- **Professional secrecy.** Decide carefully who on the team sees what. ClinicPulse separates reception, nursing, clinician, and management roles; reception cannot see medical records.
- **Installation security.** Strong passwords, HTTPS, an up-to-date server, backups, and an encrypted disk. The `data/` folder holds the database, the encryption key, the WhatsApp session, exams, and attachments: **never publish it and never leave it without a backup**.
- **Third-party credentials.** AI, Meta, WhatsApp, Pix, and other keys are yours and remain in your custody.

## 3. WhatsApp

- **Connecting by QR code (Baileys, WAHA, Evolution) is unofficial.** It imitates WhatsApp Web and is not endorsed by Meta. The number may be **restricted or banned**, especially with mass messaging or messages to people who did not ask for them.
- **Official API (WhatsApp Cloud API).** If you use it, you are subject to the [WhatsApp Business Terms](https://www.whatsapp.com/legal/business-terms) and the [WhatsApp Business Policy](https://business.whatsapp.com/policy).
- Do not send diagnoses, exam results, or detailed clinical data over WhatsApp unless the patient has agreed to that channel.

## 4. Artificial intelligence (bring your own key)

- ClinicPulse uses **the clinic's own key** with the AI provider it chooses (Claude, Gemini, OpenAI, local Ollama, and others).
- With AI turned on, the text needed to generate a reply is **sent to the provider**, under that provider's terms and privacy policy. To avoid sending patient data to third parties, use a local model (Ollama) or leave AI turned off.
- AI can be wrong. It does not diagnose or prescribe; on health topics it hands the conversation to the team.

## 5. Payments and Pix

ClinicPulse generates Pix charges using the key the clinic provides. Pix is Brazil's instant payment system. ClinicPulse does **not** process, intermediate, or hold money. Always confirm on the bank statement.

## 6. Public tables

ICD-10 (CID-10), SIGTAP (the SUS procedure table), CBO (the Brazilian occupation classification), and municipality lists come from public datasets of DATASUS and IBGE. Values and codes can change; check the official source before billing.

## 7. Prohibited use

Do not use ClinicPulse to:

- sell, transfer, or use patient data for advertising without a legal basis;
- send spam or messages to people who did not ask for them;
- commit fraud, impersonate someone, or bill improperly;
- practice a health profession illegally;
- carry out any activity that violates Brazilian law, your profession's code of ethics, or the terms of the integrated platforms.

## 8. Limitation of liability

To the extent permitted by law, the maintainers and contributors are **not liable** for data loss, leaks caused by a poorly secured installation, clinical decisions, blocked numbers, fines, lost profits, API costs, or any damage arising from the use of, or inability to use, ClinicPulse.

## 9. Changes

These terms may be updated along with the project. The version in force is the one in this file in the repository.

## 10. Contact

Questions: open an [issue](../../issues) in this repository.

---

*This text is a template for open-source projects and does not replace legal advice. If your clinic will run ClinicPulse with real patient data, consult a data protection lawyer.*
