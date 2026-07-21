# 🚀 Installation & Setup Guide

## Voraussetzungen

- Node.js (v14+)
- MongoDB (lokal oder Atlas)
- Git

## Schritt 1: Repository klonen

```bash
git clone https://github.com/Astrofn-playsz/Astrofn_cards.git
cd Astrofn_cards
```

## Schritt 2: Dependencies installieren

```bash
npm install
```

## Schritt 3: Umgebungsvariablen konfigurieren

1. Kopiere `.env.example` zu `.env`:
```bash
cp .env.example .env
```

2. Bearbeite `.env` mit deinen Werten:
```env
# MongoDB Connection (lokal)
MONGODB_URI=mongodb://localhost:27017/astrofn_cards

# Oder mit MongoDB Atlas (Cloud):
# MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/astrofn_cards

JWT_SECRET=dein_super_sicheres_secret_hier_123456
PORT=5000
NODE_ENV=development
ADMIN_PASSWORD=dein_admin_passwort_hier
FRONTEND_URL=http://localhost:3000
```

## Schritt 4: MongoDB starten

**Lokal:**
```bash
mongod
```

**Oder MongoDB Atlas verwenden:**
1. Gehe zu https://www.mongodb.com/cloud/atlas
2. Erstelle einen kostenlosen Cluster
3. Kopiere die Connection String in `.env`

## Schritt 5: Server starten

```bash
npm start
```

Oder mit Auto-Reload (Entwicklung):
```bash
npm run dev
```

Der Server läuft jetzt auf `http://localhost:5000`

## Schritt 6: Website öffnen

Öffne `http://localhost:5000` in deinem Browser

## 🎮 Test-Accounts

### Benutzer Account
- **Email**: test@example.com
- **Passwort**: test123456

Oder registriere dich neu!

### Admin-Bereich
- **URL**: http://localhost:5000/admin.html
- **Admin-Passwort**: (siehe deine `.env` - default: admin123)

## 📱 Erste Schritte

1. **Registrieren** → Neuen Benutzer-Account erstellen
2. **Login** → Anmelden
3. **Shop besuchen** → Booster-Packs öffnen
4. **Sammlung anschauen** → Deine Karten sehen
5. **Admin-Bereich** → Als Admin Karten verschenken

## 🛠️ Probleme beheben

### MongoDB verbindet sich nicht
- Stelle sicher, dass MongoDB läuft: `mongod`
- Oder nutze MongoDB Atlas (Cloud)

### CORS Fehler
- Stelle sicher, dass `FRONTEND_URL` in `.env` korrekt ist

### Port bereits in Benutzung
- Ändere `PORT` in `.env` zu z.B. 5001

### Kein Admin-Passwort Zugriff
- Überprüfe `ADMIN_PASSWORD` in `.env`

## 📦 Deployment

### Heroku
```bash
heroku create astrofn-cards
git push heroku main
```

### Vercel + MongoDB
1. Deploy Frontend auf Vercel
2. Deploy Backend auf Heroku/Railway
3. API_URL in Frontend anpassen

## 📚 API Endpoints

### Auth
- `POST /api/auth/register` - Registrierung
- `POST /api/auth/login` - Login
- `GET /api/auth/me` - Aktuellen User abrufen

### Cards
- `GET /api/cards` - Alle Karten
- `GET /api/cards/my-cards` - Meine Karten
- `POST /api/cards` (Admin) - Karte erstellen

### Packs
- `GET /api/packs` - Alle Packs
- `POST /api/packs/open/:packId` - Pack öffnen

### Users
- `GET /api/users/leaderboard` - Rangliste
- `GET /api/users/:userId` - User-Profil

### Admin
- `POST /api/admin/login` - Admin-Login
- `POST /api/admin/gift-card` - Karte verschenken
- `GET /api/admin/analytics` - Analytics abrufen

## 🎨 Anpassungen

### Farben ändern
Bearbeite `public/css/style.css`:
```css
:root {
    --primary: #FF6B35;      /* Orange */
    --secondary: #004E89;    /* Blau */
    --accent: #F77F00;       /* Gold */
}
```

### Startup-Coins ändern
In `server/models/User.js`:
```javascript
coins: {
    type: Number,
    default: 100  // Hier ändern
}
```

### Pack-Preise anpassen
Admin-Panel → Karten → Neue Karte/Pack erstellen

## ✅ Checkliste vor Go-Live

- [ ] `.env` Datei erstellt und konfiguriert
- [ ] MongoDB verbunden
- [ ] Admin-Passwort geändert
- [ ] JWT_SECRET geändert
- [ ] Erste Karten erstellt
- [ ] Pack-Preise angepasst
- [ ] Design angepasst

## 🚀 Los geht's!

Viel Spaß mit deinem Card Trading System! 🎴✨

Bei Fragen oder Problemen, erstelle ein GitHub Issue!
