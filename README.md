# Delta Labs

**Offline case register, production, challans, invoices and payments for dental labs** - Windows desktop app.

**[Try the live demo in your browser](https://vishal1948.github.io/delta-labs-demo/)** (sample lab, no install)
&nbsp;·&nbsp; **[Download for Windows](https://github.com/vishal1948/delta-labs-releases/releases/latest)**

## What it does
- **Case register**: every case with its model number, doctor, patient and work, teeth picked on a tooth chart (UR / UL / LR / LL), several kinds of work per case, due dates
- **Production board**: one column per stage (model, wax-up, metal, ceramic, finishing, QC...), drag cards or scan the **QR job slip**, late / due today / due tomorrow at a glance, history of who moved what
- **Delivery challans**: tick the finished cases for a doctor and print a numbered challan on A4
- **Monthly invoices** on two letterheads (Lab / Studio), optional GST (CGST + SGST or IGST), discount, amount in words and a **scan-to-pay UPI QR** for the right bank account
- **Payments and balances**: opening balance, payments settle the oldest dues first, statement of account, outstanding and ageing
- **Rates**: a default rate per work type and **custom rates per doctor**, kept on each case so old bills never change
- **Remakes and warranty**: free or charged remakes with the reason, warranty check of delivered work
- **Reports**: doctor-wise, work types, 12-month trend, outstanding and ageing, remakes; print or PDF
- **PDFs** saved in folders automatically (optionally password-protected) and sent to the doctor on **WhatsApp**
- **Staff logins with roles**: Admin, Staff (production, no money), Viewer, or your own roles with a tick-box per page
- **Daily backups**, also to a Google Drive folder
- **Works offline** and updates itself from this page

## Built with
Electron · Node.js · SQLite (better-sqlite3) · Bootstrap 5 + jQuery (no framework) · Express + PostgreSQL licence and
remote-support server with Ed25519-signed replies · GitHub Actions for tested builds and automatic updates ·
the web demo runs the same business code on SQLite in WebAssembly (sql.js).

## Install
Download `Delta-Labs-Setup-x.y.z.exe` from [Releases](https://github.com/vishal1948/delta-labs-releases/releases/latest) and run it.
Windows may show "Windows protected your PC" because the installer is not code-signed yet: **More info > Run anyway**.
First sign-in: **admin / admin@123** (change it in Lab Settings).

Source code is private. Contact: [github.com/vishal1948](https://github.com/vishal1948)
