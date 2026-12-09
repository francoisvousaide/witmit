# Contexte projet — witmit

Repo de code du widget witmit (widget d'annotation visuelle, produit à part entière — pas un module d'un autre site). Pilote solo : François, ingénieur non-développeur, valide chaque étape avant exécution.

## À lire avant de commencer toute session

Le suivi du produit vit dans le vault Z-Brain, Dossier *14-witmit* (`~/Documents/Claude/Z-Brain/14-witmit/`), pas dans ce repo :
1. `STATUT.md` — où en est witmit, prochaine action, blocages. Seule source valable sur l'état du projet.
2. `decisions-log.md` — les décisions prises, y compris celles des bilans de septembre.

Les anciens documents (bilans, cadrage, brief, prompts de septembre) restent dans `~/Documents/Claude/Z-Brain/03-AgenceIA/mes_outils/Outil_WitMit/`, pour l'historique seulement.

**Ce fichier ne contient que des règles stables, jamais l'avancement** — comme pour les autres projets de François (voir le même principe dans `TellUs-app/CLAUDE.md`).

## Règles de méthode
- Tutoiement, direct, sans flatterie
- Terme technique nouveau (repo, commit, policy, RLS, edge function…) → le redéfinir brièvement la première fois
- Une étape à la fois : validation de François avant de passer à la suivante ; pas de gros bloc de code sans qu'il comprenne ce qu'il fait
- `npm test` (suite Playwright, voir README) doit rester vert avant tout commit

## Principe d'architecture (non négociable)
witmit est un produit à part entière, avec sa propre infrastructure, indépendante de tous les sites qu'il équipe :
- Son propre dépôt GitHub (script servi par jsDelivr, versionné par tag)
- Son propre projet Supabase (région EU, une seule base pour tous les projets, colonne `projet`) — **jamais branché sur le Supabase d'un site hôte**
- Vercel / fonctions serveur seulement si nécessaire (tableau de bord, issue GitHub)

## Documentation du repo
- `README.md` — mode d'emploi du widget (installation, attributs `data-*`, gestes, cycle de vie)
- `archive/` — les fichiers sources d'origine (référence historique, plus utilisés directement)

## Z-Brain : Dossier et charte de portabilité

Les règles de ce projet vivent dans le vault Z-Brain (`~/Documents/Claude/Z-Brain/`), Dossier *14-witmit* ; ces fichiers sont importés à l'ouverture de chaque session sur le Mac :

@~/Documents/Claude/Z-Brain/14-witmit/INSTRUCTIONS.md
@~/Documents/Claude/Z-Brain/04-SaaS-Strategie/CHARTE-PORTABILITE.md

- En fin de session, tu fais le contrôle « Niveau 1 » de la charte (§5) ; inventaire du projet : `DEMENAGEMENT.md`.
- Pour une course autonome (session lancée puis laissée avancer, sur le Mac ou dans le cloud), tu lis d'abord la skill « course autonome » du plugin zbrain.
- Dans une session cloud, ces imports ne se chargent pas (le vault n'y est pas) : tu le dis en une ligne et tu t'en tiens au ticket et à ce fichier.
