<p align="center">
  <img src="logo-512.png" alt="AeroPartsBridge.com" width="96" height="96" />
</p>

# AeroPartsBridge.com — Official MCP Connector

[![MCP Registry](https://img.shields.io/badge/MCP_Registry-net.capit%2Faeropartsbridge-0A66C2)](https://registry.modelcontextprotocol.io/?q=net.capit%2Faeropartsbridge)
[![Transport](https://img.shields.io/badge/Transport-Streamable_HTTP-16a34a)](https://mcp-apb.capit.net/mcp)
[![Auth](https://img.shields.io/badge/Auth-OAuth_2.1_%2B_PKCE-7c3aed)](https://auth.capit.net/realms/capit)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**Remote MCP Endpoint (Streamable HTTP):** `https://mcp-apb.capit.net/mcp`  
**Platform:** [https://aeropartsbridge.com](https://aeropartsbridge.com)

**AeroPartsBridge.com** is a B2B aviation and aerospace parts marketplace connecting airlines, fleet operators, MROs, and certified part suppliers across commercial aircraft, helicopters, and professional drones.

This official remote Model Context Protocol (MCP) connector gives **existing AeroPartsBridge members** secure, authenticated access to all **39 buyer and supplier tools** directly inside Claude, ChatGPT, Codex, Cursor, VS Code, Gemini CLI, Antigravity, Windsurf, Mistral, and Perplexity.

---

## Quick Connect

Sign in via **OAuth 2.1 + PKCE** (`auth.capit.net`) with your existing [AeroPartsBridge.com](https://aeropartsbridge.com) account (no automatic account creation; log in once on the website first).

- **Claude (Web / Desktop):** *Settings › Connectors › Add custom connector* → `https://mcp-apb.capit.net/mcp`
- **ChatGPT / Codex:** *Settings › Apps / Connectors › Add MCP server* → `https://mcp-apb.capit.net/mcp`
- **Claude Code:**
  ```bash
  claude mcp add --transport http aeropartsbridge https://mcp-apb.capit.net/mcp
  ```
- **Cursor / VS Code / Windsurf / Antigravity (`.mcp.json`):**
  ```json
  {
    "mcpServers": {
      "aeropartsbridge": {
        "type": "http",
        "url": "https://mcp-apb.capit.net/mcp"
      }
    }
  }
  ```
- **Gemini CLI:**
  ```bash
  gemini extensions install https://github.com/alexiscomte/aeropartsbridge-mcp
  ```

---

## Available MCP Tools (39)

Every tool carries explicit MCP safety annotations (`readOnlyHint`, `destructiveHint`) so your AI client prompts for human confirmation before modifying or deleting data.

### 1. Part Number (PN) Catalog & Supplier Directory (4 tools — read-only)
- `pieces_rechercher` — Search the aerospace & drone parts catalog by keyword, PN prefix, aircraft category (`A` airplane, `H` helicopter, `D` drone), ATA chapter (e.g. `32`), manufacturer, aircraft model, tracked fleet, supplier, or interchangeable alternates.
- `piece_lire` — Read full part specifications, nomenclature, manufacturer, ATA chapter, applicable aircraft models, airworthiness data, and stocking supplier count.
- `piece_fournisseurs` — List verified suppliers stocking a specific PN with contact details (for subscribers).
- `fournisseur_fiche_publique` — Read a supplier or MRO's public directory profile, capabilities, and certifications.

### 2. Requests for Quotation (RFQ) & AOG Sourcing (10 tools)
- `rfq_creer` — Submit a multi-line RFQ (1 to 100 PNs) with priority (`AOG`, `URGENT`, `ROUTINE`, `STOCK`), required condition (`NE`, `NS`, `OH`, `SV`, `AR`), certification (`EASA Form 1`, `FAA 8130-3`, `Dual release`, `CoC`), delivery country, and idempotency key; automatically notifies matching suppliers.
- `mes_rfq`, `rfq_lire`, `rfq_fournisseurs` — List your RFQs, inspect line items and publication state, and retrieve matching suppliers.
- `rfq_modifier` — Update lines, urgency, delivery country, or buyer notes on an existing RFQ.
- `mes_publications`, `rfq_publier` — Manage public RFQ board visibility (`publish`, `confirm` to extend, `withdraw`, `close`).
- `rfq_supprimer` — Two-step confirmed deletion of an RFQ from your workspace.
- `demandes_publiques`, `demande_publique_lire` — Browse live buyer RFQs published on the marketplace.

### 3. Supplier & MRO Inventory Management (17 tools)
- `mes_fiches_fournisseur`, `fiche_fournisseur_modifier`, `fiche_fournisseur_revendiquer`, `fiche_fournisseur_supprimer` — View, update (safe field-level merge), claim, or delete (two-step) your supplier/MRO company profiles.
- `mes_pn`, `pn_ajouter`, `pn_corriger`, `pn_retirer`, `pn_restaurer`, `pn_signaler_manquant`, `pn_importer` — Manage your stocked Part Numbers individually or via bulk PN list import.
- `alertes_rfq`, `alertes_rfq_regler` — Configure automated RFQ alert preferences.
- `fournisseur_messages`, `fournisseur_note` — Track buyer inquiries and internal follow-up notes.
- `collaborateur_ajouter`, `collaborateur_retirer` — Manage team collaborators on your supplier profile.

### 4. Jeanne — Aviation AI Assistant (2 tools — read-only)
- `jeanne_demander` — Ask Jeanne technical or sourcing questions about aircraft parts, ATA systems, and suppliers.
- `jeanne_trouver_pieces` — Describe a component or need in natural language to identify matching Part Numbers.

### 5. Member Account & Billing Read-Only (6 tools)
- `mon_compte`, `mon_profil_modifier` — Inspect or update your buyer profile, company details, and tracked aircraft fleet.
- `abonnement_etat`, `mes_factures`, `mes_achats` — Read-only view of subscription status, invoices, and purchased supplier files (**no payments, checkouts, or subscription changes are ever performed over MCP**).
- `deconnecter` — Immediately revoke the 1-hour MCP session on AeroPartsBridge.com.

---

## Security & Guardrails

- **Scoped OAuth 2.1 + PKCE (`RFC 9728`)**: Dedicated `mcp-apb` scope and `capit-mcp-apb` audience; sessions expire after 1 hour and are never silently extended.
- **Two-Step Destructive Confirmation**: All deletion tools (`rfq_supprimer`, `fiche_fournisseur_supprimer`, `pn_retirer`, `collaborateur_retirer`) return a 10-minute HMAC confirmation code on first call without deleting anything, requiring explicit user confirmation on the second call.
- **Rate Limits & Prompt-Injection Hardening**: Strict per-member hourly write quotas; third-party text (RFQ comments, supplier descriptions, messages) is stripped of HTML and tagged as untrusted data.
- **Zero Financial Risk**: Checkout, billing mutations, and account creation are excluded by design.

### Example Prompts
- *"Search for PN `3618-1` and tell me how many verified suppliers carry it."*
- *"Create an AOG RFQ for `2 × 3618-1` requiring an `EASA Form 1` certificate for delivery in France."*
- *"Import these 40 part numbers into my supplier profile."*
- *"Which public RFQs posted this week cover ATA chapter 32?"*
- *"Ask Jeanne which starter-generator part numbers apply to the AS350."*

---

## Version française — Connecteur MCP AeroPartsBridge.com

Adresse du serveur (Streamable HTTP) : `https://mcp-apb.capit.net/mcp` — connexion OAuth avec votre compte [AeroPartsBridge.com](https://aeropartsbridge.com) existant (aucune création de compte).

### Brancher
- **Claude** : Paramètres › Connecteurs › Ajouter un connecteur personnalisé › `https://mcp-apb.capit.net/mcp`.
- **ChatGPT / Codex** : Paramètres › Applications › ajouter un serveur MCP › `https://mcp-apb.capit.net/mcp`.
- **Claude Code** : `claude mcp add --transport http aeropartsbridge https://mcp-apb.capit.net/mcp` (ou le fichier `.mcp.json` fourni).
- **Gemini CLI** : extension `gemini-extension.json` · **Antigravity** : `serverUrl` dans `mcp_config.json`.
- **Cursor, VS Code, Windsurf, Mistral, Perplexity** : ajouter un serveur MCP distant avec la même adresse.

### Outils (39)
- **Catalogue** : rechercher des pièces (texte, référence, ATA, fabricant, aéronef, drone/avion/hélicoptère, pièces interchangeables), fiche d'une pièce, fournisseurs d'une pièce (abonnés), fiche d'un fournisseur.
- **Demandes de prix (RFQ & AOG)** : créer (urgence AOG/URGENT/ROUTINE/STOCK, état NE/NS/OH/SV/AR, certificat EASA Form 1 / FAA 8130-3 / Dual release / CoC), lister, lire, modifier, publier/retirer/clore, supprimer (deux temps), fournisseurs de ma demande ; demandes publiées par les acheteurs.
- **Fiche fournisseur / MRO** : mes fiches, modifier, revendiquer, supprimer (deux temps) ; mes PN : lister, ajouter, corriger, retirer (deux temps), rétablir, signaler une pièce absente, importer une liste ; alertes de RFQ ; messages et notes de suivi ; collaborateurs.
- **Jeanne** : poser une question à l'assistante du site, ou lui décrire les pièces cherchées.
- **Compte** : profil (lecture et modification), abonnement, factures et achats en lecture seule, déconnexion.

Les outils d'écriture sont annotés (`readOnlyHint`, `destructiveHint`) ; les suppressions se font en deux temps. Aucun paiement ni souscription par le connecteur.

**Support & Privacy:** [CONFIDENTIALITE.md](CONFIDENTIALITE.md) · `contact@aeropartsbridge.com`
