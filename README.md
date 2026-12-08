# Fertilizer Calculator

A responsive, bilingual (English/Sinhala) web version of the supplied Java console application.

## Run locally
Open `index.html` in a modern web browser. No server or installation is required.

## Publish with GitHub Pages
1. Sign in to GitHub and create a new **public** repository, for example `fertilizer-calculator`.
2. Upload `index.html` and `README.md` to the repository's root folder.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Select branch **main** and folder **/(root)**, then click **Save**.
6. Wait for GitHub Pages to publish the site. The public URL will look like:
   `https://YOUR-USERNAME.github.io/fertilizer-calculator/`

## Calculation logic
The weekly rates from the supplied Java code are used as kg per hectare:
- Weeks 1–2: 50 kg/ha
- Weeks 3–4: 75 kg/ha
- Weeks 5–6: 65 kg/ha
- Weeks 7–8: 35 kg/ha
- Weeks 9–10: 35 kg/ha
- Week 11 onward: fertilizing period marked as over

Conversions:
- Hectares: rate × hectares
- Acres: rate × acres ÷ 2.471
- Perches: rate × perches ÷ 395.37
