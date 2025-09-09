# Social Trends Analyzer - Pubblicazione Online

## 🚀 Come Pubblicare la Demo su GitHub Pages (Gratuito)

### Opzione 1: GitHub Pages (Consigliato)

1. **Crea un account GitHub** (se non ce l'hai):
   - Vai su [github.com](https://github.com)
   - Clicca "Sign up" 

2. **Crea un nuovo repository**:
   - Clicca sul "+" in alto a destra → "New repository"
   - Nome: `social-trends-analyzer`
   - Seleziona "Public"
   - NON inizializzare con README
   - Clicca "Create repository"

3. **Carica i file**:
   ```bash
   # Nella cartella del progetto
   cd /Users/emilianocitarella/Desktop/social_trends_analyzer
   
   # Inizializza git
   git init
   
   # Aggiungi tutti i file
   git add .
   
   # Commit
   git commit -m "First commit"
   
   # Collega al repository (sostituisci USERNAME con il tuo)
   git remote add origin https://github.com/USERNAME/social-trends-analyzer.git
   
   # Push
   git push -u origin main
   ```

4. **Attiva GitHub Pages**:
   - Vai nelle Settings del repository
   - Scorri fino a "Pages"
   - Source: Deploy from a branch
   - Branch: main
   - Folder: / (root)
   - Clicca "Save"

5. **I tuoi link saranno**:
   - Demo Standard: `https://USERNAME.github.io/social-trends-analyzer/web_demo.html`
   - Demo Pro: `https://USERNAME.github.io/social-trends-analyzer/web_demo_pro.html`
   - Demo Lavazza: `https://USERNAME.github.io/social-trends-analyzer/lavazza_uk_demo.html`

### Opzione 2: Netlify (Ancora più semplice)

1. **Prepara una cartella con solo i file HTML**:
   ```bash
   mkdir web-demo
   cp *.html web-demo/
   ```

2. **Vai su [netlify.com](https://www.netlify.com)**

3. **Trascina la cartella `web-demo`** nell'area "Drag and drop"

4. **Link immediato!** Netlify ti darà subito un URL tipo:
   - `https://amazing-trends-12345.netlify.app`

5. **Personalizza l'URL** (opzionale):
   - Clicca su "Site settings"
   - "Change site name"
   - Scegli qualcosa come `lavazza-trends-analyzer`

### Opzione 3: Vercel (Super veloce)

1. **Installa Vercel CLI**:
   ```bash
   npm i -g vercel
   ```

2. **Nella cartella del progetto**:
   ```bash
   cd /Users/emilianocitarella/Desktop/social_trends_analyzer
   vercel
   ```

3. **Segui i prompt** e otterrai un link tipo:
   - `https://social-trends-analyzer.vercel.app`

### Opzione 4: Surge.sh (Il più veloce)

1. **Installa Surge**:
   ```bash
   npm install -g surge
   ```

2. **Pubblica**:
   ```bash
   cd /Users/emilianocitarella/Desktop/social_trends_analyzer
   surge
   ```

3. **Scegli un dominio** tipo:
   - `lavazza-trends.surge.sh`

## 📱 Link di Esempio Funzionanti

Se pubblichi con uno di questi metodi, avrai link come:

**GitHub Pages:**
- `https://tuousername.github.io/social-trends-analyzer/lavazza_uk_demo.html`

**Netlify:**
- `https://lavazza-trends.netlify.app/lavazza_uk_demo.html`

**Vercel:**
- `https://lavazza-trends.vercel.app/lavazza_uk_demo.html`

**Surge:**
- `https://lavazza-trends.surge.sh/lavazza_uk_demo.html`

## 🔧 File index.html per Homepage

Crea anche un file index.html per avere una homepage: