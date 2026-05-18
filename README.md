# ⚡ SmartEnergy AI Web

> Plateforme intelligente de supervision, contrôle et optimisation énergétique avec React (Vite), Node.js (Express), MongoDB, FastAPI (Machine Learning) et ESP32.

---

## 📂 Organisation Générale du Projet

Le projet est divisé en blocs indépendants pour permettre à chaque membre de travailler en parallèle :

```
SmartEnergy-AI-Web/
├── frontend/        # React : interfaces utilisateur (SAGNON) et administrateur (SORHO)
├── backend/         # Node.js / Express / MongoDB : API centrale (NGBESSO)
├── ia_module/       # Python / FastAPI / Machine Learning : prédictions et anomalies (NGBESSO)
├── iot_module/      # ESP32 / capteurs / simulation : partie électronique (MAMADOU & CISSÉ)
├── docs/            # Cahier des charges, rapport, captures, diagrammes (Toute l'équipe)
└── README.md        # Présentation et guide d'installation
```

---

## 👥 Répartition des Responsabilités & Démarrage

### 1. 🗄️ NGBESSO (Backend + IA + Intégration globale)
* **Dossiers** : `backend/` + `ia_module/`
* **Rôle** : API REST, base MongoDB, authentification JWT, mails, intégration des modèles d'IA et de l'IoT.
* **Lancement Rapide** :
  ```bash
  # Côté Backend Express
  cd backend
  npm install
  npm run dev

  # Côté Module IA FastAPI
  cd ia_module
  pip install -r requirements.txt
  uvicorn main:app --reload --port 8000
  ```

### 2. 🎨 SAGNON (Frontend Utilisateur)
* **Dossiers** : `frontend/src/pages/user/` + composants associés
* **Rôle** : Dashboard utilisateur, IoT Live, IA Energy, alertes, notifications, rapports de consommation.
* **Lancement Rapide** :
  ```bash
  cd frontend
  npm install
  npm run dev
  ```

### 3. 🛡️ SORHO (Frontend Admin + Pages publiques)
* **Dossiers** : `frontend/src/pages/public/` + `frontend/src/pages/admin/`
* **Rôle** : Pages Welcome, Connexion, Inscription, Dashboard Admin, Gestion des utilisateurs, Configuration des seuils.
* **Lancement Rapide** :
  ```bash
  cd frontend
  npm install
  npm run dev
  ```

### 4. 🔌 CISSÉ (IoT Câblage / Montage physique)
* **Dossiers** : `iot_module/docs/`
* **Rôle** : Choix des composants (DHT22, ACS712, relais, ESP32), câblage physique, schéma de montage et documentation des pins.

### 📟 MAMADOU (IoT Connexion / Programmation ESP32 & Simulation)
* **Dossiers** : `iot_module/esp32_smartenergy/` + `iot_module/simulation/`
* **Rôle** : Code C++ ESP32, Wi-Fi, envoi des mesures JSON, écoute des commandes ON/OFF et simulateurs JS.
* **Lancement Rapide** (Simulateur de test sans matériel) :
  ```bash
  # Lancer l'envoi de fausses mesures d'énergie vers le backend
  cd iot_module/simulation
  npm install
  node simulate_sensors.js
  ```

---

## 🌐 Guide GitHub de l'Équipe

Pour travailler sans bloquer les autres membres, suivez ces règles simples :

1. **Cloner le projet** :
   ```bash
   git clone <URL_DU_REPO_GITHUB>
   cd SmartEnergy-AI-Web
   ```
2. **Créer votre branche** avant de coder :
   * Backend/IA (Ngbesso) : `git checkout -b feature/backend-ia`
   * Front-User (Sagnon) : `git checkout -b feature/front-user`
   * Front-Admin (Sorho) : `git checkout -b feature/front-admin`
   * IoT-ESP32 (Mamadou) : `git checkout -b feature/iot-code`
   * IoT-Câblage (Cissé) : `git checkout -b feature/iot-docs`
3. **Commiter régulièrement** avec des messages clairs :
   ```bash
   git add .
   git commit -m "feat: ajout du formulaire de connexion"
   ```
4. **Pousser vos modifications** sur GitHub :
   ```bash
   git push origin feature/votre-nom-de-branche
   ```
5. **Prévenir l'équipe** avant de fusionner (*merge*) vos modifications sur la branche principale `main` !

---

*SmartEnergy AI Web - 2026. Fièrement développé par NGBESSO, SAGNON, SORHO, CISSÉ et MAMADOU.*
