# 📅 Quartzbase

**Le planning d'un restaurant, vérifié au regard du Code du travail.**

Quartzbase est un SaaS de planning et de gestion d'équipe pour la restauration et le commerce. Le gérant construit sa semaine, l'application signale les règles non respectées, et chaque salarié retrouve ses horaires sur son téléphone.

**Essayer sans inscription :** [côté gérant](https://quartzbase.fr/demo?role=manager) · [côté salarié](https://quartzbase.fr/demo?role=employee) *(données fictives)*

[← Retour au portfolio](README.md)

---

## Sommaire

- [Le problème](#le-problème)
- [Comment ça marche](#comment-ça-marche)
- [Le produit en images](#le-produit-en-images)
- [Les fonctionnalités](#les-fonctionnalités)
- [Le moteur de conformité](#le-moteur-de-conformité)
- [Sous le capot](#sous-le-capot)
- [Ma démarche](#ma-démarche)

---

## Le problème

Faire un planning, c'est résoudre un casse-tête chaque semaine : couvrir les services, respecter les contrats, gérer les congés et les remplacements, sans oublier les repos et les durées maximales imposés par la loi.

Quartzbase fonctionne comme **un collègue qui relit le planning avec le Code du travail à la main** : il montre ce qui coince, cite l'article et propose une correction. La décision reste au gérant.

## Comment ça marche

```mermaid
flowchart LR
    A[🧑‍🍳 Préparer la semaine] --> B[⚖️ Vérifier les règles]
    B -->|Écart détecté| A
    B -->|Planning validé| C[📣 Publier]
    C --> D[📱 L'équipe consulte et pointe]
    D --> E[📤 Suivre et exporter]
```

## Le produit en images

### Le tableau de bord du gérant

Présence, heures planifiées, congés en attente, retards et points de conformité sur un seul écran.

![Tableau de bord du gérant](quartzbase-accueil.png)

### Le planning de la semaine

Les services de chaque salarié, le total d'heures, les heures supplémentaires et le coût salarial estimé.

![Planning hebdomadaire](quartzbase-planning-semaine.png)

### La conformité

Chaque écart est classé par gravité, avec le salarié et le jour concernés.

![Écran de conformité](quartzbase-conformite.png)

### Côté salarié, sur téléphone

<img src="quartzbase-salarie-mobile.jpg" alt="Accueil du salarié sur téléphone" width="300">

## Les fonctionnalités

| Domaine | Ce que fait Quartzbase |
|---|---|
| **Planifier** | Grille hebdomadaire en glisser-déposer, brouillon puis publication, génération automatique sous contraintes, coût salarial calculé en direct |
| **Suivre le temps** | Badgeuse mobile à code PIN, comparaison entre heures prévues et pointées, oublis de pointage, retards |
| **Gérer l'équipe** | Dossiers salariés, contrats (CDI, CDD, extra, temps partiel), congés et soldes, disponibilités |
| **Remplacer** | Échanges de services entre collègues, créneaux à pourvoir, classement des remplaçants possibles |
| **Sortir les données** | Récapitulatifs PDF, agenda (iCal), préparation de la DSN mensuelle (format NEODeS), API en lecture, webhooks, Slack |
| **Assister** | Assistant conversationnel, résumé hebdomadaire, aide à la rédaction de documents RH |

### Deux espaces, deux besoins

| 🧑‍💼 Le gérant | 🧑‍🍳 Le salarié |
|---|---|
| Construit et publie le planning | Consulte ses horaires |
| Valide les congés et les échanges | Demande un congé ou un échange |
| Surveille les alertes et les retards | Pointe son arrivée et son départ |
| Exporte les données | Prend un créneau disponible |

## Le moteur de conformité

C'est le cœur du produit : **17 règles**, toutes couvertes par des tests automatisés.

```mermaid
flowchart LR
    P[🗓️ Planning] --> M[⚙️ 17 règles]
    S[👤 Âge et contrat] --> M
    C[📚 Convention collective] --> M
    M --> R1[🔴 10 critiques]
    M --> R2[🟠 6 alertes]
    M --> R3[🔵 1 information]
```

### Durées et repos

| Contrôle | Seuil | Article |
|---|---|---|
| Repos quotidien | 11 h consécutives | L3131-1 |
| Durée par jour | 10 h | L3121-18 |
| Durée par semaine | 48 h | L3121-20 |
| Moyenne sur 12 semaines | 44 h | L3121-22 |
| Repos hebdomadaire | 35 h sur 7 jours glissants | L3132-2 |
| Jours consécutifs | 6 | L3132-1 |
| Amplitude de la journée | 13 h | L3121-1 et L3131-1 |
| Pause | 20 min au-delà de 6 h | L3121-16 |

### Organisation du travail

| Contrôle | Ce qui est signalé | Article |
|---|---|---|
| Travail de nuit | Au moins 1 h entre 21 h et 6 h | L3122-2 |
| Travail du dimanche | Dérogation à vérifier | L3132-3 |
| Temps partiel | Plus d'une coupure dans la journée | L3123-23 |
| Contrat | Heures prévues au-delà du contrat | L3123-8 et L3121-28 |

### Salariés mineurs

| Contrôle | Seuil | Article |
|---|---|---|
| Durée par jour | 8 h | L3162-1 |
| Durée par semaine | 35 h | L3162-1 |
| Travail de nuit | Interdit de 22 h à 6 h (dès 20 h avant 16 ans) | L3163-1 |
| Repos quotidien | 12 h (14 h avant 16 ans) | L3164-1 |
| Pause | 30 min par tranche de 4 h 30 | L3162-3 |

L'âge est calculé **à la date du service** : un salarié qui change de tranche d'âge change de règles au bon moment.

### Les limites, clairement

- Le moteur **signale**, il ne bloque pas la publication et ne remplace pas un avis juridique.
- Il ne calcule ni la paie ni les majorations.
- Il ne gère pas les accords d'entreprise ni les dérogations.
- La règle sur les coupures à temps partiel dépend de la convention collective et reste à confirmer juridiquement.

## Sous le capot

```mermaid
flowchart TD
    U[📱 Gérant et salariés] --> APP[Application Next.js sur Vercel]
    APP --> DB[(Supabase : données et connexion)]
    APP --> PAY[Stripe : abonnements]
    APP --> MAIL[Resend : emails]
    APP --> AI[API Anthropic : assistant]
    APP --> MON[Sentry : suivi des erreurs]
```

| Couche | Technologie |
|---|---|
| Application | Next.js 14, React 18, TypeScript |
| Interface | Tailwind CSS, Radix UI |
| Données | Supabase (PostgreSQL), cloisonnement par établissement avec Row Level Security |
| Paiements | Stripe |
| Qualité | Tests Vitest, intégration continue GitHub Actions |

**En chiffres** (décembre 2026)

| Lignes de TypeScript | Pages | Routes d'API | Migrations SQL | Tests automatisés |
|:---:|:---:|:---:|:---:|:---:|
| 62 000+ | 63 | 100+ | 90+ | 296 |

## Ma démarche

Je ne suis pas développeur de formation. Je définis le besoin, je fais les choix produit et je construis avec **Claude Code**.

```mermaid
flowchart LR
    B[💡 Besoin terrain] --> V1[🔨 Première version]
    V1 --> AU[🔍 Audit]
    AU --> FIX[🔧 Corrections et tests]
    FIX --> AU
    FIX --> ON[🚀 Mise en ligne]
```

Ce que ce projet m'a appris :

- qu'une première version va vite, mais que la fiabilité demande bien plus de travail ;
- qu'un test automatisé protège une règle mieux qu'une relecture ;
- qu'il faut vérifier une correction sur la base réelle, pas seulement dans le code.

[← Retour au portfolio](README.md)
