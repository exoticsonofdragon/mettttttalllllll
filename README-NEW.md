# Cyber Nexus - Premium Gaming Dashboard

Un'interfaccia web moderna e futuristica con tema scuro, estetica minimale e animazioni avanzate. Una piattaforma gaming premium con design glassmorphismo, accenti neon e microinterazioni sofisticate.

## 🎨 Caratteristiche

### Design
- **Tema Dark Moderno**: Sfondo nero/grigio scuro con colori complementari
- **Accenti Neon**: Blu elettrico, violetto, ciano e rosa neon per contrasti visivi
- **Glassmorphism**: Card con blur e trasparenza per effetti vetrati premium
- **Gradiente Animato**: Sfondo con movimenti di gradiente sottili e sfumati
- **Particelle Animate**: Particelle fluttuanti create dinamicamente

### Animazioni (✨ PRINCIPALE)
- ✅ Sfondo completamente animato con gradienti mobili e particelle
- ✅ Tutti i pulsanti hanno hover, press e effetti glow
- ✅ Tutti i testi hanno animazione di apparizione con fade + slide + glow
- ✅ Transizioni di pagina smooth (fade/slide/scale)
- ✅ Card fluttuano leggermente su hover
- ✅ Spinner di caricamento neon animato
- ✅ Micro-interazioni su ogni elemento
- ✅ Chat message list con animazioni di apparizione progressive

## 🛠️ Stack Tecnologico

- **Framework**: Next.js 16.1.6 (React 19)
- **Linguaggio**: TypeScript
- **Styling**: Tailwind CSS con configurazione estesa
- **Animazioni**: Framer Motion
- **Font**: Inter e Poppins (Google Fonts)

## 🚀 Come Iniziare

### Prerequisiti
- Node.js 18+ e npm

### Installazione

```bash
# Navigare alla cartella del progetto
cd metestsite

# Installare dipendenze
npm install

# Avviare il server di sviluppo
npm run dev
```

Il server sarà disponibile su `http://localhost:3000`

### Build per Produzione

```bash
# Compilare il progetto
npm run build

# Avviare il server di produzione
npm start
```

## 📁 Struttura Progetto

```
src/
├── app/
│   ├── layout.tsx              # Layout principale
│   ├── page.tsx                # Home page
│   ├── globals.css             # Stili globali
│   ├── dashboard/
│   │   └── page.tsx            # Dashboard page
│   ├── verify/
│   │   └── page.tsx            # Verification page
│   └── game/
│       └── [id]/
│           └── page.tsx        # Game detail page
├── components/
│   ├── AnimatedBackground.tsx  # Background animato con particelle
│   ├── NeonButton.tsx          # Pulsante neon riutilizzabile
│   ├── GlassmorphicCard.tsx    # Card glassmorpho riutilizzabile
│   └── LoadingSpinner.tsx      # Spinner neon animato
├── types/
│   └── index.ts                # Type definitions
└── data/
    └── games.ts                # Dati giochi e messaggi demo
```

## 🎯 Pagine Implementate

### 🏠 Home Page (`/`)
- Sfondo animato a schermo intero
- Logo/titolo centrato con animazione di entrata
- Pulsante CTA principale "Enter Dashboard" con glow neon
- Effetti decorativi fluttuanti

### 🔐 Human Verification Page (`/verify`)
- Checkbox di verifica moderna con animazione
- Spinner di caricamento neon durante la verifica
- Transizione animata di conferma
- Pulsante "Verify & Continue"

### 📊 Dashboard Page (`/dashboard`)
- Grid di 6 card (3 colonne su desktop, responsive)
- Ogni card con:
  - Bordo neon colorato
  - Categoria badge
  - Emoji icona decorativa
  - Animazione su hover (scale + glow)
  - Click per accedere a dettagli

### 🎮 Game/Package Detail Page (`/game/[id]`)
- Chat Discord-style completa con:
  - Username e avatar
  - Testo messaggio con timestamp
  - Animazioni progressive di apparizione
- Stats footer con metriche
- Pulsante indietro animato

## 🎨 Personalizzazione

### Aggiungere Giochi
Modifica `/src/data/games.ts`:

```typescript
export const games: Game[] = [
  {
    id: '7',
    name: 'Nuovo Gioco',
    description: 'Descrizione',
    category: 'Categoria',
  },
]
```

### Modificare Colori Neon
Aggiorna `tailwind.config.ts`:

```typescript
colors: {
  'neon-blue': '#00d4ff',
  'neon-violet': '#c700ff',
  'neon-cyan': '#00fff0',
  'neon-pink': '#ff006e',
}
```

## 📱 Responsività

L'app è completamente responsive:
- **Mobile**: Layout single column
- **Tablet**: Layout 2 colonne
- **Desktop**: Layout 3 colonne

## ⚡ Performance

- Next.js Turbopack per compilazione ultra-veloce
- Code Splitting automatico
- CSS Minimization con Tailwind
- Lazy Loading dei componenti

---

**Creato con ❤️ per premium gaming experiences**
