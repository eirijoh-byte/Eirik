# Eirik Chatbot - Netlify Deployment

Chat med Eirik, en 47 år gammel tillitsvalgt på Giske ungdomsskole! 🎓

## Slik deployer du til Netlify:

### Steg 1: Forbered filene
Du har nå alle filene du trenger:
- `index.html` - Chatbot-grensesnittet
- `netlify/functions/chat.js` - Backend som snakker med Claude API
- `netlify.toml` - Netlify konfigurasjon
- `package.json` - Avhengigheter

### Steg 2: Opprett GitHub repository (anbefalt)
1. Gå til github.com og logg inn
2. Klikk "New repository"
3. Gi den et navn (f.eks. "eirik-chatbot")
4. Last opp alle filene til repository

### Steg 3: Deploy til Netlify
1. Gå til **netlify.com** og logg inn (gratis konto)
2. Klikk "Add new site" → "Import an existing project"
3. Velg "Deploy with GitHub" og velg ditt repository
4. Netlify vil automatiskDetektere innstillingene
5. Klikk "Deploy site"

### Steg 4: Legg til API-nøkkel
1. I Netlify dashboard, gå til **Site settings** → **Environment variables**
2. Klikk "Add a variable"
3. Navn: `ANTHROPIC_API_KEY`
4. Verdi: Din API-nøkkel fra console.anthropic.com (starter med `sk-ant-`)
5. Klikk "Save"

### Steg 5: Redeploy
1. Gå til "Deploys" i Netlify
2. Klikk "Trigger deploy" → "Deploy site"
3. Vent noen sekunder

### Ferdig! 🎉
Du får nå en URL som f.eks. `https://eirik-chatbot.netlify.app`
Del denne linken med hvem du vil - API-nøkkelen er skjult og trygg!

---

## Alternativ: Deploy uten GitHub (drag-and-drop)

1. Pakk alle filene i en ZIP-fil
2. Gå til netlify.com og logg inn
3. Dra ZIP-filen til "Sites" området
4. Følg Steg 4 og 5 over for å legge til API-nøkkel

---

## Få din Anthropic API-nøkkel:
1. Gå til **console.anthropic.com**
2. Registrer deg (gratis)
3. Få $5 gratis credits
4. Opprett API-nøkkel under "API Keys"

---

## Sikkerhet ✅
- API-nøkkelen er lagret som miljøvariabel i Netlify
- Brukere ser aldri nøkkelen
- All kommunikasjon går via din backend

## Support
Hvis noe ikke fungerer:
- Sjekk at miljøvariabelen `ANTHROPIC_API_KEY` er riktig satt
- Se deploy logs i Netlify for feilmeldinger
- Sjekk at du har credits igjen på Anthropic-kontoen din
