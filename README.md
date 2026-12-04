# Maleck Parfums — Boutique en ligne

**Boutique e-commerce d'une marque de parfums en Mauritanie**, bilingue arabe / français, avec commande en paiement à la livraison et un tableau de bord pour gérer le catalogue et les commandes sans toucher au code.

**Site en ligne :** https://maleckparfums.shop

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?logo=supabase&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?logo=cloudflare&logoColor=white)

| Ordinateur | Mobile |
|---|---|
| ![Accueil sur ordinateur](captures/desktop.jpg) | ![Accueil sur mobile](captures/mobile.jpg) |

## Fonctionnalités

**Boutique**
- Interface bilingue arabe (RTL) / français, changement de langue instantané
- Catalogue de parfums filtrable (homme, femme, tous)
- Commande en paiement à la livraison, enregistrée en base puis transmise sur WhatsApp
- Bouton WhatsApp flottant, design responsive mobile-first

**Tableau de bord (accès protégé)**
- Connexion administrateur
- Gestion des parfums : ajout, modification, prix, photos, visibilité
- Suivi des commandes et réglages de la boutique

## Architecture

- **Front-end :** HTML, CSS et JavaScript natif, sans framework, pour un chargement rapide
- **Back-end :** Supabase (PostgreSQL, authentification, stockage des photos)
- **Sécurité :** Row Level Security. Un visiteur peut seulement passer une commande et lire les produits visibles ; il ne voit jamais les commandes des autres
- **Hébergement :** Cloudflare, domaine personnalisé, en-têtes de sécurité et de cache

## Code source

Projet réalisé pour un client : le code source est privé. Ce dépôt présente le projet ; une démonstration détaillée est possible sur demande.

## Auteur

**Mohamed El Moustapha Mohamed El Maouloud** — Full Stack Developer
[Portfolio](https://moustapha2230.github.io) · [LinkedIn](https://www.linkedin.com/in/mohamed-el-moustapha-mohamed-el-maouloud)
