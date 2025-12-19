# AP.A.M Backend

Backend Flask/MySQL pour la plateforme AP.A.M.

## Installation

### 1. Installer les dépendances Python
```bash
pip install -r requirements.txt
```

### 2. Configurer MySQL
Assurez-vous que MySQL est installé et en cours d'exécution.

### 3. Créer la base de données
```bash
mysql -u root -p < setup_db.sql
```

### 4. Configuration
Copiez `.env.example` vers `.env` et modifiez selon votre configuration :
```bash
cp .env.example .env
```

## Lancement

```bash
python app.py
```

Le serveur démarre sur `http://localhost:5000`

## Endpoints API

### Authentification
- `POST /login` - Connexion patient/professionnel

### Patients
- `GET /patient` - Liste des patients (avec recherche ?q=)
- `GET /patient/<id>` - Détails d'un patient
- `POST /patient` - Créer un patient
- `PUT /patient/<id>` - Modifier un patient
- `DELETE /patient/<id>` - Supprimer un patient

### Rendez-vous
- `GET /rdv` - Liste des RDV
- `POST /rdv` - Créer un RDV
- `PUT /rdv/<id>` - Modifier un RDV
- `DELETE /rdv/<id>` - Supprimer un RDV

### Dossiers Médicaux
- `GET /dossier/<patient_id>` - Dossier médical d'un patient
- `PUT /dossier/<id>` - Modifier un dossier

### Prescriptions
- `POST /prescription` - Créer une prescription
- `GET /prescription/<patient_id>` - Prescriptions d'un patient
- `DELETE /prescription/<id>` - Supprimer une prescription

### Résultats de Tests
- `POST /resultat_test` - Ajouter un résultat
- `DELETE /resultat_test/<id>` - Supprimer un résultat

### Statistiques
- `GET /stats` - Stats dashboard (total patients, RDV à venir)

### Professionnels
- `GET /pro_sante/<id>` - Profil professionnel
- `PUT /pro_sante/<id>` - Modifier profil
