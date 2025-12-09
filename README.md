# 🚀 IoT Italia Hub

> **Colmare il Divario Digitale. Costruire il Futuro.**

IoT Italia Hub è una piattaforma web innovativa dedicata alla riduzione del gender gap nel settore tecnologico italiano, con particolare focus sull'ICT (Information and Communication Technology).

## 📊 Il Problema

Il divario di genere nel settore tecnologico non è solo un numero, è un'**occasione mancata**. In Italia, la percentuale di donne occupate nel settore ICT è significativamente inferiore rispetto agli uomini, con variazioni regionali marcate. Questo progetto nasce per:

- **Rendere visibile l'invisibile**: Fornire dati chiari e accessibili sul gender gap regionale
- **Facilitare l'accesso**: Connettere talenti con opportunità di formazione e lavoro
- **Ispirare il cambiamento**: Celebrare i successi e promuovere modelli di riferimento

## ✨ Funzionalità Principali

### 🗺️ Mappa Interattiva del Divario Digitale
- Visualizzazione regionale della percentuale di donne nel settore ICT
- Dati in tempo reale con tooltip informativi
- Statistiche nazionali e regionali comparative

### 👤 Per le Persone
- **Formazione & Upskilling**: Corsi selezionati e certificazioni
- **Lavora dove conti**: Portale aziende inclusive con opportunità di lavoro
- **Progetti Collaborativi**: Spazio per collaborare e creare impatto

### 🏢 Per le Aziende
- **Company Portal**: Registrazione e visibilità nel network
- **Talent Search**: Accesso a profili qualificati e diversificati
- **D&I Analytics**: Strumenti per guidare strategie di Diversity & Inclusion

### 🏆 Wall of Fame STEM
- Galleria animata di donne che hanno fatto la storia della scienza e tecnologia
- Storie ispiratrici e modelli di riferimento

### 🔐 Sistema di Autenticazione
- Registrazione e login utente/azienda
- Gestione profilo personalizzato
- Protezione delle rotte con autorizzazione basata su ruoli

## 🛠️ Tecnologie Utilizzate

### Frontend
- **React 18** - Libreria UI
- **TypeScript** - Type safety
- **Vite** - Build tool ultra-veloce
- **React Router** - Navigazione SPA

### Styling & UI
- **TailwindCSS** - Utility-first CSS framework
- **Framer Motion** - Animazioni fluide e interattive
- **Lucide React** - Icone moderne

### Dati & Visualizzazioni
- **react-simple-maps** - Mappe interattive
- **D3.js** - Scale e manipolazione dati
- **GeoJSON** - Dati geografici Italia

### State Management
- **React Context API** - Gestione stato autenticazione
- **LocalStorage** - Persistenza dati utente (demo)

## 🚀 Installazione e Utilizzo

### Prerequisiti
- Node.js (v16 o superiore)
- npm o yarn

### Setup

- Scaricare la cartella del progetto dal seguente link drive: https://drive.google.com/file/d/1-Wn4y7rNWjqdvHu5yuAUIGzgaf6WlOEp/view?usp=sharing
- Aprire la cartella del progetto e per un avvio rapido e semplice scegliere tra uno dei due file di avvio (avvio_MacOS.command / avvio_Windows.bat)
- L'applicazione sarà disponibile su `http://localhost:5173/`
- Aprire il seguente link sul proprio browser.

### Credenziali Demo
Per testare l'applicazione:
- **Email**: admin@gmail.com
- **Password**: admin

## 📁 Struttura del Progetto

```
gender-hack-web/
├── public/
│   ├── iot-logo-icon.png
│   └── ...
├── src/
│   ├── components/
│   │   ├── Layout.tsx           # Layout principale con navbar
│   │   └── AuthModal.tsx        # Modal login/registrazione
│   ├── context/
│   │   ├── AuthContext.tsx      # Gestione autenticazione
│   │   └── ToastContext.tsx     # Sistema notifiche
│   ├── data/
│   │   └── mockData.ts          # Dati regionali e Wall of Fame
│   ├── pages/
│   │   ├── Home.tsx             # Homepage con mappa e mission
│   │   ├── auth/
│   │   │   └── CompanyRegister.tsx
│   │   └── dashboard/
│   │       ├── DashboardLayout.tsx
│   │       ├── Profile.tsx
│   │       ├── Training.tsx
│   │       ├── Projects.tsx
│   │       ├── Jobs.tsx
│   │       └── CompanyPortal.tsx
│   ├── App.tsx                  # Router principale
│   ├── main.tsx                 # Entry point
│   └── index.css                # Stili globali
├── package.json
├── vite.config.ts
├── tailwind.config.js
└── tsconfig.json
```

## 🎨 Design System

Il progetto utilizza un design system coerente con:
- **Color Palette**:
  - Primary (Pink): Per elementi femminili e CTA
  - Secondary (Blue): Per elementi corporate
  - Slate: Backgrounds e testi
- **Tipografia**: Font system-ui con fallback ottimizzati
- **Animations**: Transizioni fluide con Framer Motion
- **Glassmorphism**: Effetti glass per pannelli e card

## 🌐 Fonti Dati

I dati sul gender gap nel settore ICT provengono da fonti istituzionali:
- Eurostat
- ISTAT
- Osservatori nazionali sul lavoro digitale

## 🤝 Contribuire

Contributi, issue e feature request sono benvenuti!

1. Fai un Fork del progetto
2. Crea il tuo Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit delle modifiche (`git commit -m 'Add some AmazingFeature'`)
4. Push al Branch (`git push origin feature/AmazingFeature`)
5. Apri una Pull Request

## 📝 Roadmap

- [ ] Integrazione con API reali per dati in tempo reale
- [ ] Sistema di matching AI tra candidati e aziende
- [ ] Sezione blog e risorse educative
- [ ] Gamification e badge achievements
- [ ] Multilingua (IT/EN)
- [ ] Mobile app companion

## 📄 Licenza

Distribuito sotto licenza MIT. Vedi `LICENSE` per maggiori informazioni.

## 👥 Autori

**Lorenzo Masciullo**

## 🙏 Ringraziamenti

- Openpolis per i dati GeoJSON dell'Italia
- Comunità open-source per le librerie utilizzate
- Tutte le donne che hanno ispirato questo progetto

---

⭐ **Se questo progetto ti è utile, lascia una stella!**

🌍 **Insieme possiamo colmare il divario digitale.**
