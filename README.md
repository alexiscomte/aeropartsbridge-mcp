# AeroPartsBridge.com — connecteur MCP

Adresse du serveur (Streamable HTTP) : `https://mcp-apb.capit.net/mcp` — connexion OAuth avec votre compte AeroPartsBridge.com existant (aucune création de compte).

## Brancher
- **Claude** : Paramètres › Connecteurs › Ajouter un connecteur personnalisé › l'adresse ci-dessus.
- **ChatGPT / Codex** : Paramètres › Applications › ajouter un serveur MCP › l'adresse ci-dessus.
- **Claude Code** : `claude mcp add --transport http aeropartsbridge https://mcp-apb.capit.net/mcp` (ou le fichier `.mcp.json` fourni).
- **Gemini CLI** : extension `gemini-extension.json` · **Antigravity** : `serverUrl` dans `mcp_config.json`.
- **Cursor, VS Code, Windsurf, Mistral, Perplexity** : ajouter un serveur MCP distant avec la même adresse.

## Outils (39)
- **Catalogue** : rechercher des pièces (texte, référence, ATA, fabricant, aéronef, drone/avion/hélicoptère), fiche d'une pièce, fournisseurs d'une pièce (abonnés), fiche d'un fournisseur.
- **Demandes de prix (RFQ)** : créer, lister, lire, modifier, publier/retirer/clore, supprimer (deux temps), fournisseurs de ma demande ; demandes publiées par les acheteurs.
- **Fiche fournisseur** : mes fiches, modifier, revendiquer, supprimer (deux temps) ; mes PN : lister, ajouter, corriger, retirer (deux temps), rétablir, signaler une pièce absente, importer une liste ; alertes de RFQ ; messages et notes de suivi ; collaborateurs.
- **Jeanne** : poser une question à l'assistante du site, ou lui décrire les pièces cherchées.
- **Compte** : profil (lecture et modification), abonnement, factures et achats en lecture seule, déconnexion.

Les outils d'écriture sont annotés ; les suppressions se font en deux temps. Aucun paiement.
Exemples : « Cherche le 3618-1 et dis-moi combien de fournisseurs l'ont », « Crée une RFQ AOG pour 2 × 3618-1 en EASA Form 1 », « Ajoute ces 40 PN à ma fiche fournisseur », « Quelles demandes publiées cette semaine concernent l'ATA 32 ? », « Demande à Jeanne quelles pièces de démarreur existent pour l'AS350 ».
Support : contact@aeropartsbridge.com.
