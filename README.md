# Maxence Burté — Portfolio

Salut, moi c'est Max 👋 Je crée des applications pour résoudre des problèmes concrets. Je ne suis pas développeur de formation : je définis le besoin, je conçois le produit et je le construis avec **Claude Code**.

## En un coup d'œil

| Application | Le problème résolu | Technologies principales |
|---|---|---|
| [**Quartzbase**](#-quartzbase) | Faire les plannings d'un restaurant sans enfreindre le Code du travail | Next.js · Supabase · Stripe |
| [**Budget Perso**](#-budget-perso) | Savoir où part son argent | Next.js · Supabase · Recharts |
| [**Contacts SMS**](#-contacts-sms) | Transformer des fiches contact en base clients exploitable | Next.js · Supabase · PapaParse |

---

## 📅 Quartzbase

**SaaS de planning et de conformité au droit du travail français**, pour la restauration et le commerce.

![Tableau de bord Quartzbase](quartzbase-accueil.png)

[quartzbase-accueil.png](https://github.com/burtemaxence-ux/Portfolio/blob/main/quartzbase-accueil.png)

*Version démo, données fictives.*

- Planning hebdomadaire en glisser-déposer, brouillon puis publication
- Génération automatique du planning sous contraintes
- Badgeuse mobile, congés et échanges de services entre collègues
- 17 règles de contrôle du Code du travail, couvertes par des tests
- Récapitulatifs PDF, exports et API

**Technologies :** Next.js · TypeScript · Tailwind CSS · Supabase · Stripe · Vercel

**Essayer :** [côté gérant](https://quartzbase.fr/demo?role=manager) · [côté salarié](https://quartzbase.fr/demo?role=employee)

---

## 💰 Budget Perso

**Application de gestion de budget personnel**, pensée pour le téléphone et installable comme une appli (PWA).

- Plusieurs comptes : courant, espèces, épargne, titres-restaurant
- Budgets calés sur le jour de la paie
- Opérations et règles récurrentes
- Graphiques d'analyse et export des données

```mermaid
flowchart LR
    A[💳 Opérations] --> B[🗂️ Catégories] --> C[🎯 Budgets] --> D[📈 Analyses]
```

**Technologies :** Next.js · TypeScript · Tailwind CSS · Recharts · Supabase · Vercel

---

## 📇 Contacts SMS

**Application de gestion de contacts clients et de campagnes SMS.**

- Import de fiches contact (VCF) ou de fichiers CSV
- Mise au bon format des numéros et gestion des doublons
- Recherche, ajout et suppression de contacts
- Export CSV
- Messages personnalisés avec le prénom, coût estimé avant envoi
- Désinscription des destinataires par STOP

```mermaid
flowchart LR
    A[📄 Fichier VCF ou CSV] --> B[🧹 Nettoyage des numéros] --> C[👥 Base contacts]
    C --> D[📊 Export CSV]
    C --> E[💬 Campagne SMS]
```

**Technologies :** Next.js · TypeScript · Tailwind CSS · Supabase · PapaParse · Vercel

---

## 🛠️ Ma façon de travailler

1. Partir d'un besoin réel
2. Construire une première version avec Claude Code
3. Vérifier, auditer, corriger
4. Mettre en ligne
