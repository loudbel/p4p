# p4p — thème Shopify

Thème de boutique en ligne basé sur **Dawn 5.0.0**, le thème de référence de Shopify, personnalisé pour une activité de services.

## Personnalisations

- **Page Services dédiée** — `templates/page.services.liquid`
- **Section « Services Header »** — `sections/services-header.liquid`, entièrement configurable depuis l'éditeur de thème :
  - titre et description (rich text)
  - couleur de fond
  - image de fond
  - image « shape » décorative
  - image de bas de section
  - blocs image via le schéma `blocks`
- **Header de page ajusté** (image de fond) et réglages du thème retravaillés
- Contenus et sections modifiés via l'éditeur de thème (commits `shopify[bot]`)

## Structure

| Dossier | Rôle |
|---|---|
| `layout/` | gabarits de page (`theme.liquid`, `password.liquid`) |
| `templates/` | templates JSON (Online Store 2.0) + `page.services.liquid` |
| `sections/` | 42 sections, dont `services-header` |
| `snippets/` | 47 snippets réutilisables |
| `assets/` | CSS et JS du thème (75 fichiers) |
| `locales/` | 52 fichiers de traduction (fournis par Dawn) |
| `config/` | schéma et réglages du thème |

## Prévisualiser / installer

**Avec Shopify CLI (recommandé)**

```bash
npm install -g @shopify/cli
shopify theme dev --store votre-boutique.myshopify.com
```

**Sans CLI**

1. Zipper le contenu du dépôt (pas le dossier parent)
2. Admin Shopify → **Boutique en ligne → Thèmes → Ajouter un thème → Importer un fichier zip**

## Personnaliser la page Services

1. Éditeur de thème → **Pages** → `services`
2. Section **Services Header** : titre, description, image de fond, shape, image basse
3. Ajouter des blocs image si nécessaire

## Crédits

- Basé sur [Dawn](https://github.com/Shopify/dawn) 5.0.0 — licence MIT
- Projet de 2022, conservé comme référence
