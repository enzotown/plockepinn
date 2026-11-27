# Plockepinn

Plockepinn (spillikins / mikado) för barn 4–7 år, på svenska, med Kotten vid bänken. Tio färgade
pinnar ligger i en hög: barnet drar ut en pinne som ligger fritt — en pinne som ligger under en
annan vickar bara till — och varje pinne som lossnar räknas högt och läggs i rännan längst ner.
När alla tio är ute räknar Kotten dem tillsammans med barnet.

Tränar finmotorik och grepp, planering ("vilken pinne ligger överst?") och räkning 1–10 med
ett-till-ett. Ingen förlust, ingen klocka, ingen text att läsa.

- Live: https://spel.shipholm.dev/plockepinn/ (undermapp till hubben) — eget repo
  `enzotown/plockepinn` väntar på en ledig appplats på Shipholm (kontot har 50/50 appar).
- Källa: `spel/plockepinn/` i monorepot. Publiceras med `bash verktyg/publicera.sh spel hubben`
  efter att mappen kopierats till `hubben/plockepinn/`.
- Röster: `ljud/` (Shipholm TTS, `verktyg/rost.py plockepinn`, 17 meningar), reserv är
  webbläsarens talsyntes om en fil skulle saknas.

## Regeln i koden

Fysiken är inte simulerad. Varje pinne har ett `z` (ritordning), och en pinne går att ta när minst
40 % av dess längd ligger fritt — alltså inte täckt av en pinne med högre `z`. Täckningen räknas i
44 punkter längs pinnen mot de pinnar som ligger ovanpå; skuggan där en pinne korsar en annan ritas
på samma ställen, så det barnet ser stämmer med det som händer. Den översta pinnen är alltid fri,
så en hög kan aldrig gå i baklås.

Högen byggs i fem riktningar (några pinnar ligger nästan parallellt), så pinnar korsar varandra
snett och täcker en lång sträcka av varandra. Testkrok: `window.__pp` (`state()`, `free()`,
`point(z)`, `tap(z)`, `tapUnder()`, `drag(z,dx,dy)`).

## AI i appen

Innehållet — text, lärarsidans formuleringar och den svenska rösten — skrevs med AI när spelet
byggdes och ligger färdigt som data i appen. Ingen AI körs när barnet spelar, inget skickas till
nät för innehåll, och inget barns data lämnar enheten (bara offline-cache i webbläsaren).
