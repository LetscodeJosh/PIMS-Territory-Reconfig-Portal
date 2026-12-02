# SFE Admin Portal (v.1.0.4)

Welcome to the **HCP Nexus — SFE Admin Portal** (Territory Reconfiguration Portal) repository. This enterprise web application allows Sales Force Effectiveness (SFE) Leads and District Managers to reconfigure territories, manage MedRep resignations, execute portfolio doctor handovers, and review institution proposals with 1:1 ERPNext masterlist synchronization.

See [`RELEASE_NOTES.md`](./RELEASE_NOTES.md) for the complete `v.1.0.4` release notes and active feature matrix.

---

## Active Release Versions

| Version       | Track    | Date       | Git Tag   | Summary                                                                                                                                                                                                                                                                                                                                                                                            |
| :------------ | :------- | :--------- | :-------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **`v.1.0.4`** | Current  | 2026-12-02 | `v.1.0.4` | Fixed `Inactive` territories displaying `Unassigned Rep` instead of the actual deactivated MedRep's name (persisted across reload in ERPNext while keeping HCP App 1:1 sync), updated top-left header branding (`SFE Admin Portal` + new HCP Nexus logo) and Login Page dark-navy `HN+` icon, and replaced the header hamburger/X icon with an interactive collapse/pop-up arrow beside `PORTAL NAVIGATION`. |
| **`v.1.0.3`** | Previous | 2026-12-02 | `v.1.0.3` | Rebranded to **HCP Nexus • SFE Admin Portal** with new top-left banner logo and Login Page icon (removed login subheader), fixed page refresh logout/login flash with clean white loading screen and server-validated session persistence, and bumped version to `v.1.0.3`.                                                                                                                          |
| **`v.1.0.2`** | Previous | 2026-12-01 | `v.1.0.2` | Fixed `Inactive` button persistence across Territory Tree & Table Grid View (Frappe-sanitizer-proof ERPNext Comment sync + `add_comment` fallback), dynamic searchable Program selector with live ERPNext sync & duplicate detector, Territory Manager `→` Open Link Edit/Rename modal, streamlined New Sales Person modal, mobile-parity 5 Institution status cards, and `v.1.0.2` header badge. |
| **`v.1.0.1`** | Previous | 2026-11-27 | `v.1.0.1` | Live ERPNext Institution Approval `status` sync & HCP Nexus App propagation (`HCP Account` / `HCP` / `HCP Profile Submission`), Grid Edit territory rename `(CODE)` &rarr; `Sales Person` + `custom_user_id` 1:1 sync fix, zero-ghost Streamlit creation/bulk-add safeguards, 8-second live background polling, and `v.1.0.1` header version badge.                                                 |
| **`v.1.0.0`** | Previous | 2026-11-26 | `v.1.0.0` | Strict live-only ERPNext dropdowns (zero hardcoded rosters, `localStorage` caches, or temporary `shared_territory_state.json`), GCP Staging Territory/Sales Person root bootstrap & Frappe CSRF handling, 1:1 HCP App MedRep availability sync (`territory_manager` + `custom_user_id`), and zero-hardcoded-dataset enforcement across all 11 ERPNext DocTypes.                                    |
| **`v.0.1.3`** | Previous | 2026-11-20 | `v.0.1.3` | Authoritative live ERPNext territory deletion sync & auto-pruning of deleted records in `shared_territory_state.json`, with `pending_erp_sync` offline protection and top header `v.0.1.3` version badge.                                                                                                                                                                                        |
| **`v.0.1.2`** | Previous | 2026-11-20 | `v.0.1.2` | Top header version badge, animated hamburger toggle, Sales Person `(CODE)` rename sync, subtree-preserving tree search, bidirectional Table Grid &harr; Tree View sync, dynamic Row Actions (`Vacant` / `Inactive` / `Transfer Doctor`), streamlined status confirmation modal, clearer Audit Trail, zero decorative icons, `Bulk Operation` & intelligent Bulk Rename, and cleaned Archive tab. |
| **`v.0.1.1`** | Previous | 2026-11-10 | `v.0.1.1` | Bug fix & stability release: MedRep tagging status validation, Table Grid column alignment, ERPNext direct deletion sync, Archive Vault terminology, permanent Enterprise Light Mode, and UAT #7/#8/#9 fixes.                                                                                                                                                                                      |
| **`v.0.1.0`** | Initial  | 2026-10-18 | `v.0.1.0` | Initial standalone Territory Reconfiguration Web Portal release: dedicated `VERSION` tracking, Realignment/Archive Vault, Summary Report & Audit Trail, strict no-deletion workflow, and interactive first-time user guide.                                                                                                                                                                        |

---

## Deployment Options

This repository supports two production deployment models:

### Option 1: Pure GCP Compute Engine (Bare-Metal Linux via PuTTY) — Recommended for Enterprise

Deploy directly onto a **Google Cloud Platform (GCP) Compute Engine VM** using standard Linux tools (`systemd`, `nginx`, `python3-venv`).

- **Zero Docker, Zero Container Extensions**.
- Runs 24/7 as an autonomous background service (`pims-portal.service`).
- Includes Nginx reverse proxy with WebSocket support and optional free Let's Encrypt SSL.
- Follow the complete step-by-step runbook in [`GCP_DEPLOYMENT_GUIDE.md`](./GCP_DEPLOYMENT_GUIDE.md).

**Quick 1-Command Installation via PuTTY:**

```bash
git clone https://github.com/LetscodeJosh/PIMS-Territory-Reconfig-Portal.git ~/pims-portal
cd ~/pims-portal
bash deploy/gcp/install.sh
```

---

### Option 2: Streamlit Community Cloud (Zero Server Management)

Deploy in 3 minutes via Streamlit's hosted cloud service:

1. Fork or push this repository to GitHub.
2. Sign in to **[share.streamlit.io](https://share.streamlit.io/)**.
3. Select this repository (`main` branch) with main file path `app.py`.
4. Add secrets in Streamlit Cloud Settings $\rightarrow$ Secrets if connecting to a custom ERPNext endpoint:
   ```toml
   ERPNEXT_URL = "https://your-erpnext-domain.com"
   ```
5. Click **Deploy!**

---

## Repository Structure

```
PIMS-Territory-Reconfig-Portal/
├── app.py                                  # Streamlit enterprise runner & gateway connector
├── requirements.txt                        # Python dependencies (streamlit>=1.35.0)
├── territory_reconfiguration_portal.html   # Standalone web app (1:1 ERPNext Tree, CRUD, Login)
├── index.html                              # Web app alias for hosting platforms
├── secure_frappe_gateway.py                # Cyber-grade Frappe API proxy & anti-BOLA/IDOR sentinel
├── .env.example                            # Production environment template
├── VERSION                                 # Active standalone portal version tracker (v.1.0.2)
├── GCP_DEPLOYMENT_GUIDE.md                 # Complete GCP bare-metal deployment runbook
├── RELEASE_NOTES.md                        # Formal release notes & UAT changelog
├── .streamlit/
│   └── config.toml                         # Port binding, theme & performance configuration
└── deploy/
    └── gcp/                                # Pure GCP bare-metal deployment suite
        ├── install.sh                      # Turnkey 1-command installer script
        ├── nginx-pims.conf                 # Hardened Nginx reverse proxy with WebSocket support
        ├── pims-portal.service             # Production systemd unit file (24/7 auto-restart)
        ├── update.sh                       # 1-command update script for future releases
        └── setup_ssl.sh                    # Free Let's Encrypt SSL certificate installer
```

---

## Security & ERPNext Integration Standard

- **Zero Hardcoded Secrets**: All endpoints and service account credentials can be configured via environment variables (`.env`) or Streamlit secrets.
- **Masterlist Protection**: Permanent deletion is disabled in the web portal. Unused territories are safely archived to the Archive Vault.
- **Resilient Failover**: Cached structures and session recovery ensure the portal remains responsive during transient backend interruptions.
