# 📚 Guida Completa GitHub Pages per Social Trends Analyzer

## 🎯 Cosa otterrai
Un sito web pubblico e gratuito accessibile da:
- `https://[tuo-username].github.io/social-trends-analyzer/`

## 📋 Prerequisiti
- Un account GitHub (gratuito)
- I file del progetto sul tuo computer

---

## 🚀 METODO 1: Caricamento via Browser (Più Semplice)

### Passo 1: Crea Account GitHub
1. Vai su [github.com](https://github.com)
2. Clicca **"Sign up"** in alto a destra
3. Inserisci:
   - Username (esempio: `emilianocitarella`)
   - Email
   - Password
4. Verifica l'email

### Passo 2: Crea Nuovo Repository
1. Una volta loggato, clicca sul **"+"** in alto a destra
2. Seleziona **"New repository"**
3. Compila:
   - Repository name: `social-trends-analyzer`
   - Description: `AI-powered social media trends analyzer with VEO 3 integration`
   - ✅ **Public** (IMPORTANTE!)
   - ❌ NON spuntare "Add a README file"
4. Clicca **"Create repository"**

### Passo 3: Carica i File via Browser
1. Nella pagina del repository appena creato, clicca **"uploading an existing file"**
2. **Trascina tutti i file** dalla cartella:
   `/Users/emilianocitarella/Desktop/social_trends_analyzer/`
   
   I file da trascinare sono:
   - `index.html`
   - `web_demo.html`
   - `web_demo_pro.html`
   - `lavazza_uk_demo.html`
   - `PUBBLICAZIONE_ONLINE.md`

3. In basso, scrivi un messaggio tipo: `"Initial upload"`
4. Clicca **"Commit changes"**

### Passo 4: Attiva GitHub Pages
1. Nel tuo repository, clicca su **"Settings"** (icona ingranaggio)
2. Scorri fino alla sezione **"Pages"** nel menu laterale
3. In **"Source"**, seleziona:
   - Source: `Deploy from a branch`
   - Branch: `main`
   - Folder: `/ (root)`
4. Clicca **"Save"**

### Passo 5: Attendi e Accedi
1. GitHub mostrerà un messaggio: _"Your site is ready to be published at..."_
2. **Attendi 2-10 minuti** per la prima pubblicazione
3. Il tuo sito sarà disponibile a:
   ```
   https://[tuo-username].github.io/social-trends-analyzer/
   ```

---

## 💻 METODO 2: Via Terminale (Per Sviluppatori)

### Passo 1: Installa Git
```bash
# Verifica se Git è installato
git --version

# Se non è installato, su Mac:
brew install git
```

### Passo 2: Configura Git
```bash
git config --global user.name "Tuo Nome"
git config --global user.email "tua-email@example.com"
```

### Passo 3: Inizializza e Carica
```bash
# Vai nella cartella del progetto
cd /Users/emilianocitarella/Desktop/social_trends_analyzer

# Inizializza Git
git init

# Aggiungi tutti i file
git add .

# Fai il primo commit
git commit -m "Initial commit - Social Trends Analyzer"

# Aggiungi il repository remoto (SOSTITUISCI username)
git remote add origin https://github.com/TUO-USERNAME/social-trends-analyzer.git

# Rinomina il branch principale in 'main'
git branch -M main

# Carica tutto su GitHub
git push -u origin main
```

### Passo 4: Attiva GitHub Pages
Segui il "Passo 4" del Metodo 1.

---

## 🎨 METODO 3: GitHub Desktop (Interfaccia Grafica)

### Passo 1: Scarica GitHub Desktop
1. Vai su [desktop.github.com](https://desktop.github.com)
2. Scarica e installa l'app

### Passo 2: Login e Crea Repository
1. Apri GitHub Desktop
2. File → **"Add Local Repository"**
3. Scegli: `/Users/emilianocitarella/Desktop/social_trends_analyzer`
4. Se chiede di inizializzare, clicca **"Create Repository"**

### Passo 3: Pubblica
1. Clicca **"Publish repository"** in alto
2. Nome: `social-trends-analyzer`
3. ✅ Keep this code private (deseleziona per renderlo pubblico)
4. Clicca **"Publish repository"**

### Passo 4: Attiva GitHub Pages
Segui il "Passo 4" del Metodo 1.

---

## 🔗 I Tuoi Link Finali

Una volta completato, avrai questi link pubblici:

```
Homepage:
https://[tuo-username].github.io/social-trends-analyzer/

Demo Standard:
https://[tuo-username].github.io/social-trends-analyzer/web_demo.html

Demo Pro con VEO 3:
https://[tuo-username].github.io/social-trends-analyzer/web_demo_pro.html

Demo Lavazza UK:
https://[tuo-username].github.io/social-trends-analyzer/lavazza_uk_demo.html
```

---

## 🛠️ Troubleshooting

### ❌ "404 Not Found"
- Attendi 10 minuti dalla prima attivazione
- Verifica che il repository sia **Public**
- Controlla che GitHub Pages sia attivato in Settings

### ❌ "Failed to load"
- Assicurati che `index.html` sia nella root
- Verifica che tutti i file siano stati caricati

### ❌ "Permission denied"
- Il repository deve essere Public
- Verifica di essere loggato con il tuo account

---

## 🚀 Aggiornare il Sito

### Via Browser:
1. Vai nel repository su GitHub
2. Clicca sul file da modificare
3. Clicca sull'icona matita ✏️
4. Modifica e clicca "Commit changes"

### Via Terminale:
```bash
# Dopo aver modificato i file localmente
git add .
git commit -m "Update: descrizione modifiche"
git push
```

---

## 💡 Tips Professionali

### Custom Domain (Opzionale)
1. Compra un dominio (es: `trends.lavazza.com`)
2. In Settings → Pages → Custom domain
3. Segui le istruzioni DNS

### Analytics (Opzionale)
Aggiungi Google Analytics modificando `index.html`:
```html
<!-- Prima di </head> -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_MEASUREMENT_ID');
</script>
```

### SEO Optimization
Aggiungi in ogni file HTML:
```html
<meta name="description" content="AI-powered social trends analyzer for Lavazza UK">
<meta name="keywords" content="social trends, AI, coffee, Lavazza, analytics">
<meta property="og:title" content="Social Trends Analyzer">
<meta property="og:description" content="Discover trending topics across social platforms">
<meta property="og:image" content="https://[tuo-username].github.io/social-trends-analyzer/preview.png">
```

---

## ✅ Checklist Finale

- [ ] Account GitHub creato
- [ ] Repository `social-trends-analyzer` creato
- [ ] Tutti i file caricati
- [ ] GitHub Pages attivato
- [ ] Sito accessibile online
- [ ] Link condiviso con il team

---

## 🎉 Congratulazioni!

Il tuo Social Trends Analyzer è ora online e accessibile da chiunque nel mondo!

### Prossimi Passi:
1. Condividi il link con colleghi/clienti
2. Aggiungi il link al tuo portfolio
3. Monitora il traffico con GitHub Insights

### Supporto:
- [GitHub Pages Documentation](https://pages.github.com/)
- [GitHub Community Forum](https://github.community/)

---

*Guida creata per il progetto Social Trends Analyzer - Lavazza UK Edition*