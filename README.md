# 🏥 MediCare — Prise de rendez-vous médicaux en ligne

![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=nextdotjs)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-6-2D3748?logo=prisma&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)

**MediCare** est une application web de gestion de rendez-vous médicaux. Elle met en relation des **patients** et des **médecins** : le médecin publie ses créneaux de disponibilité, le patient réserve en ligne, puis le médecin confirme ou annule la demande.

> Projet académique réalisé à l'Institut Polytechnique de Dakar (IPD).

---

## 📑 Sommaire

- [Fonctionnalités](#-fonctionnalités)
- [Aperçu](#-aperçu)
- [Technologies](#-technologies)
- [Modèle de données](#-modèle-de-données)
- [Installation](#-installation)
- [Variables d'environnement](#-variables-denvironnement)
- [Scripts disponibles](#-scripts-disponibles)
- [API](#-api)
- [Dépannage](#-dépannage)
- [Auteur](#-auteur)

---

## ✨ Fonctionnalités

### 👤 Espace patient
- Inscription et connexion sécurisées
- Tableau de bord : RDV en attente, RDV confirmés, paiements en attente
- Consultation de la liste des médecins
- Réservation d'un rendez-vous sur un créneau disponible
- Suivi du statut de chaque rendez-vous (`EN_ATTENTE`, `CONFIRME`, `ANNULE`)
- Suivi des paiements
- Gestion du profil (genre, situation matrimoniale, date et lieu de naissance, adresse)

### 🩺 Espace médecin
- Tableau de bord : RDV en attente, RDV confirmés, disponibilités libres
- Gestion des disponibilités (date, heure de début, heure de fin)
- Consultation des demandes de rendez-vous, avec confirmation ou annulation
- Liste des patients
- Gestion du profil

### 🔐 Sécurité
- Mots de passe hachés avec **bcrypt**
- Deux rôles distincts : `PATIENT` et `MEDECIN`

---

## 📸 Aperçu

### Authentification

| Connexion | Inscription |
|:---:|:---:|
| <img src="docs/screenshots/connexion.png" alt="Page de connexion" width="400"> | <img src="docs/screenshots/inscription.png" alt="Page d'inscription" width="400"> |

### Espace patient

| Tableau de bord | Profil |
|:---:|:---:|
| <img src="docs/screenshots/patient-accueil.png" alt="Accueil patient" width="400"> | <img src="docs/screenshots/patient-profil.png" alt="Profil patient" width="400"> |

### Espace médecin

| Tableau de bord | Disponibilités | Profil |
|:---:|:---:|:---:|
| <img src="docs/screenshots/medecin-accueil.png" alt="Accueil médecin" width="270"> | <img src="docs/screenshots/medecin-disponibilites.png" alt="Disponibilités du médecin" width="270"> | <img src="docs/screenshots/medecin-profil.png" alt="Profil médecin" width="270"> |

---

## 🛠 Technologies

| Domaine | Technologie |
|---|---|
| Framework | Next.js 16 (App Router) |
| Interface | React 19, Tailwind CSS 4 |
| Langage | TypeScript |
| ORM | Prisma |
| Base de données | PostgreSQL |
| Sécurité | bcrypt |

---

## 🗄 Modèle de données

```mermaid
erDiagram
    USER ||--o{ DISPONIBILITE : "publie (médecin)"
    USER ||--o{ RDV : "réserve (patient)"
    USER ||--o{ RDV : "reçoit (médecin)"

    USER {
        int id PK
        string nom
        string prenom
        string email UK
        string mdp
        Role role "PATIENT | MEDECIN"
        string genre
        string situationMatrimoniale
        datetime dateNaissance
        string lieuNaissance
        string adresse
        datetime createdAt
    }

    DISPONIBILITE {
        int id PK
        int medecinId FK
        datetime date
        string heureDebut
        string heureFin
        boolean disponible
        datetime createdAt
    }

    RDV {
        int id PK
        int patientId FK
        int medecinId FK
        int disponibiliteId
        datetime date
        string heure
        StatutRDV statut "EN_ATTENTE | CONFIRME | ANNULE"
        boolean paiement
        datetime createdAt
    }
```

---

## 🚀 Installation

### Prérequis

- [Node.js](https://nodejs.org/) 20 ou supérieur
- [PostgreSQL](https://www.postgresql.org/download/) installé et démarré
- [Git](https://git-scm.com/)

### Étapes

**1. Cloner le dépôt**

```bash
git clone https://github.com/IkhalilFall/RV_clinique.git
cd RV_clinique
```

**2. Installer les dépendances**

```bash
npm install
```

**3. Créer la base de données**

```bash
psql -U postgres -c "CREATE DATABASE clinique_db;"
```

**4. Configurer l'environnement**

Créer un fichier `.env` à la racine du projet (voir [Variables d'environnement](#-variables-denvironnement)).

**5. Appliquer les migrations et générer le client Prisma**

```bash
npx prisma migrate dev --name init
npx prisma generate
```

**6. Lancer l'application**

```bash
npm run dev
```

L'application est accessible sur **http://localhost:3000**.

**7. (Optionnel) Visualiser la base de données**

```bash
npx prisma studio
```

---

## 🔧 Variables d'environnement

Créer un fichier `.env` à la racine, à côté de `package.json` :

```env
DATABASE_URL="postgresql://postgres:MOT_DE_PASSE@localhost:5432/clinique_db?schema=public"
```

| Variable | Description |
|---|---|
| `DATABASE_URL` | URL de connexion PostgreSQL (`utilisateur`, `mot de passe`, `hôte`, `port`, `base`) |

> ⚠️ Ne jamais publier le fichier `.env` : il doit figurer dans `.gitignore`.
> Si le mot de passe contient des caractères spéciaux (`@`, `#`, `/`, `:`), il faut les encoder (par exemple `@` devient `%40`).

---

## 📜 Scripts disponibles

| Commande | Description |
|---|---|
| `npm run dev` | Lance le serveur de développement |
| `npm run build` | Compile l'application pour la production |
| `npm run start` | Lance l'application compilée |
| `npx prisma migrate dev` | Applique les migrations en développement |
| `npx prisma generate` | Régénère le client Prisma |
| `npx prisma studio` | Ouvre l'interface graphique de la base |

---

## 🔌 API

| Route | Description |
|---|---|
| `/api/auth/register` | Inscription d'un patient ou d'un médecin |
| `/api/auth/login` | Connexion |
| `/api/profil` | Consultation et mise à jour du profil |
| `/api/medecins` | Liste des médecins |
| `/api/disponibilites` | Gestion des créneaux de disponibilité |
| `/api/rdv` | Création et liste des rendez-vous |
| `/api/rdv/[id]` | Détail d'un rendez-vous, confirmation ou annulation |
| `/api/paiement` | Suivi du paiement d'un rendez-vous |

### Cycle de vie d'un rendez-vous

```
Patient réserve un créneau  →  EN_ATTENTE  →  Médecin confirme  →  CONFIRME
                                    │
                                    └──────→  Médecin annule    →  ANNULE
```

---

## 🩹 Dépannage

| Problème | Solution |
|---|---|
| `Environment variable not found: DATABASE_URL` | Vérifier que `.env` est à la racine. Si le projet contient un `prisma.config.ts`, y ajouter `import "dotenv/config";` en première ligne |
| `P1000` (authentification échouée) | Le mot de passe dans `DATABASE_URL` est incorrect |
| `P1001` (serveur injoignable) | Le service PostgreSQL n'est pas démarré |
| `P1003` (base introuvable) | Créer la base : `psql -U postgres -c "CREATE DATABASE clinique_db;"` |
| `P3019` (changement de provider) | Supprimer le dossier `prisma/migrations` si l'historique vient d'une autre base (MySQL par exemple), puis relancer `npx prisma migrate dev --name init` |

---

## 👨‍💻 Auteur

**Ibrahima Khalil Fall**
Licence STI, Institut Polytechnique de Dakar (IPD)

- GitHub : [@IkhalilFall](https://github.com/IkhalilFall)
- LinkedIn : [Ibrahima Khalil Fall](https://www.linkedin.com/in/ibrahima-khalil-fall-a84342224)
