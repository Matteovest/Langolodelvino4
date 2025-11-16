# 🍷 L'Angolo del Vino - Sito Web Enoteca

Sito web professionale per l'enoteca "L'Angolo del Vino" a Viterbo (La Quercia). Design minimal, elegante e moderno ottimizzato per la vendita online di vini.

## ✨ Caratteristiche

- **Design Responsive**: Ottimizzato per desktop, tablet e mobile (iOS e Android)
- **Carrello Shopping**: Sistema di carrello con LocalStorage
- **Multi-pagina**: Navigazione intuitiva tra sezioni
- **Animazioni**: Effetti dinamici e transizioni fluide
- **Touch-friendly**: Supporto completo per dispositivi touch
- **Ottimizzato per Mobile**: Menu hamburger, dropdown touch-friendly, animazioni ottimizzate

## 📁 Struttura del Progetto

```
.
├── index.html              # Homepage
├── chi-siamo.html          # Pagina Chi Siamo
├── prodotti.html           # Pagina prodotti completa
├── vini-rossi.html         # Pagina vini rossi
├── vini-bianchi.html       # Pagina vini bianchi
├── bollicine.html          # Pagina bollicine e spumanti
├── vino-sfuso.html         # Pagina vino sfuso
├── contatti.html           # Pagina contatti
├── carrello.html           # Pagina carrello
├── styles.css              # Stili CSS completi
├── script.js               # JavaScript per funzionalità
├── images/                 # Cartella immagini prodotti
│   ├── aimè-pecorino.jpg
│   ├── amarone-tommasi.jpg
│   ├── bianco-grignanello.jpg
│   ├── donna-walda.jpg
│   ├── le-lase-pinot-grigio.jpg
│   ├── le-lase-prima-lux.jpg.jpg
│   ├── leonardi-metodo-classico.jpg.jpg
│   ├── negus-cascina-del-colle.jpg
│   ├── perlage-zharpi.jpg.jpg
│   ├── violone-le-lase.jpg
│   └── negozio-copertina.jp.jpg
└── README.md               # Questo file
```

## 🚀 Come Pubblicare su GitHub Pages

### 1. Crea un Repository su GitHub

1. Vai su [GitHub.com](https://github.com) e accedi
2. Clicca su "New repository"
3. Nome repository: `enoteca-langolo-del-vino` (o un nome a tua scelta)
4. Seleziona "Public" (necessario per GitHub Pages gratuito)
5. **NON** inizializzare con README, .gitignore o licenza
6. Clicca "Create repository"

### 2. Carica i File

**Opzione A: Usando GitHub Web Interface**
1. Nel repository appena creato, clicca "uploading an existing file"
2. Trascina tutti i file necessari:
   - Tutti i file `.html`
   - `styles.css`
   - `script.js`
   - Cartella `images/` completa
3. Clicca "Commit changes"

**Opzione B: Usando Git da Terminale**
```bash
# Inizializza Git (se non già fatto)
git init

# Aggiungi tutti i file
git add index.html chi-siamo.html prodotti.html vini-rossi.html vini-bianchi.html bollicine.html vino-sfuso.html contatti.html carrello.html styles.css script.js images/

# Commit
git commit -m "Initial commit - Sito enoteca L'Angolo del Vino"

# Aggiungi il remote (sostituisci USERNAME e REPO_NAME)
git remote add origin https://github.com/USERNAME/REPO_NAME.git

# Push
git branch -M main
git push -u origin main
```

### 3. Attiva GitHub Pages

1. Nel repository, vai su **Settings**
2. Scorri fino a **Pages** (nella sidebar sinistra)
3. In **Source**, seleziona:
   - Branch: `main` (o `master`)
   - Folder: `/ (root)`
4. Clicca **Save**
5. Il sito sarà disponibile su: `https://USERNAME.github.io/REPO_NAME`

## 🎨 Tecnologie Utilizzate

- **HTML5**: Struttura semantica
- **CSS3**: Design moderno con variabili CSS, flexbox, grid
- **JavaScript (Vanilla)**: Nessuna dipendenza esterna
- **Google Fonts**: Playfair Display e Inter
- **LocalStorage**: Persistenza carrello

## 📱 Compatibilità

- ✅ Chrome/Edge (ultime versioni)
- ✅ Firefox (ultime versioni)
- ✅ Safari (iOS e macOS)
- ✅ Mobile browsers (iOS Safari, Chrome Mobile)

## 🔧 Funzionalità Principali

### Carrello Shopping
- Aggiungi/rimuovi prodotti
- Modifica quantità
- Totale automatico
- Persistenza con LocalStorage
- Link WhatsApp per ordini

### Navigazione
- Menu hamburger responsive
- Dropdown touch-friendly
- Smooth scroll
- Link attivi

### Contatti
- Link Google Maps
- Link telefono (tel:)
- Link Instagram
- Orari di apertura

## 📞 Informazioni Enoteca

- **Nome**: L'Angolo del Vino
- **Indirizzo**: Via del Santuario, 8 - Frazione La Quercia, 01100 Viterbo (VT)
- **Telefono**: +39 340 214 3560
- **Instagram**: [@la_cantina_di_paola](https://www.instagram.com/la_cantina_di_paola)

## 🛠️ Sviluppo Locale

Per testare il sito localmente:

```bash
# Con Python 3
python -m http.server 8000

# Con Python 2
python -m SimpleHTTPServer 8000

# Con Node.js (se hai http-server installato)
npx http-server -p 8000
```

Poi apri: `http://localhost:8000`

## 📝 Note

- Le immagini dei prodotti devono essere nella cartella `images/`
- Il carrello usa LocalStorage del browser
- Il link WhatsApp nel checkout usa il numero: +39 340 214 3560
- Il sito è completamente statico, non richiede server backend

## 📄 Licenza

Questo progetto è proprietario di L'Angolo del Vino.

---

**Sviluppato con ❤️ per L'Angolo del Vino**
