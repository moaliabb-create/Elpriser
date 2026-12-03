# Elblik – din egen elpris-app

Gratis, statisk PWA til GitHub Pages. Ingen server, npm-installation, API-nøgle eller abonnement. Byvalg: Holte (standard), Frederiksberg og København, alle DK2. Der gemmes ikke privat adresse.

## Installér via GitHub
1. Pak ZIP-filen ud på din computer eller i Filer på iPhone.
2. Log ind på https://github.com og opret et nyt offentligt repository, f.eks. `elblik`. Vælg evt. Add README, så repository har en main-branch.
3. Vælg Add file → Upload files. Upload **indholdet** af ZIP-filen (inklusive `icons`-mappen), ikke selve ZIP-filen. `index.html` skal ligge i repository-roden. Commit changes.
4. Gå til Settings → Pages → Build and deployment → Source: Deploy from a branch. Vælg `main` og `/ (root)` → Save.
5. Når Pages viser det publicerede link, åbn det i Safari, typisk `https://DIT-BRUGERNAVN.github.io/elblik/`.
6. På iPhone: Del → Føj til hjemmeskærm → Tilføj (evt. slå Åbn som webapp til). Del samme link med andre, som kan installere det på deres egne telefoner.

## Sådan virker appen
- Officielle spotpriser: Energinet, `DayAheadPrices`, DK2. 15-minutters pris omregnet fra DKK/MWh til DKK/kWh. Timevisning er gennemsnittet af kvartererne. Dansk tidszone, også sommer/vintertid. Morgendagens priser offentliggøres normalt omkring 13–14.
- 7-dages visning: i dag + de seks følgende kalenderdage. Egen historisk median af samme ugedag og time i de seneste otte uger. Mindst tre historiske observationer kræves. Prognosen er timebaseret, ikke en officiel fremtidig kvarterspris. Nye officielle data erstatter automatisk prognosen. Historisk interkvartilspænd vises i prisdetaljen, men er ikke et statistisk konfidensinterval.
- Pris: som standard estimeret variabel totalpris inkl. moms. Radius C-tariffer i 2026 inkl. moms (vinter: 13,3/39,8/119,4 øre; sommer: 13,3/19,9/51,8 øre); lavlast 00–06, spidslast 17–21, øvrige timer højlast. Energinet 2026: 4,3 + 7,2 øre ekskl. moms; 2027: 5,6 + 4,9 øre ekskl. moms. Elafgift 2026–27: 0,8 øre ekskl. moms. Faste abonnementer er ikke inkluderet. Kontrollér nettarif på din elregning og ændr den ved behov. Radius-satser efter 2026 er ikke verificeret og bruges kun som estimat, indtil du retter dem. Satser efter 2027 skal også opdateres i koden.
- Planlægning: sammenligner alle tilgængelige sammenhængende kvarterer inden en valgt frist (maks. slutningen af den viste 7-dages periode), med jævnt energiforbrug. Vask/tør/opvask-presets er eksempler; indtast egne tal. Beregningen bruger altid totalpris. Som standard udelades kl. 23–07. Appen starter ikke apparater. Følg producentens sikkerhedsvejledning og kør dem under forsvarlige forhold.
- Appen gemmer seneste hentede priser og indstillinger på telefonen. Appskallen virker offline efter første onlinebesøg, men nye priser kræver internet. Normal opdatering højst hver 30. minut, når appen er åben, og manuel opdatering er mulig. Der er ingen baggrundsovervågning eller pushnotifikationer.
- Hvis Energinet ikke svarer, prøves Elprisen lige nu for i dag/i morgen; reservekilden kræver 15-minutters data. Ingen opdigtede data. Manglende priser markeres eller vises som tydelig historisk prognose, hvis nok historik er gemt.

## Kilder
- https://energidataservice.dk/guides/api-guides
- https://api.energidataservice.dk/dataset/DayAheadPrices (Energinet, CC BY 4.0)
- https://www.elprisenligenu.dk/elpris-api (reservekilde)
- https://radiuselnet.dk/historiske-priser/
- https://gridzeno.com/dk/nettarif/radius-elnet/
- https://www.ft.dk/samling/20241/almdel/KEF/bilag/385/3063337/index.htm
- https://skat.dk/erhverv/afgifter-paa-varer-og-ydelser-punktafgifter/nyhedsbrev-afgifter/midlertidig-nedsaettelse-af-elafgiften-i-2026-og-2027

## Lokal test og begrænsninger
JavaScript er uden tredjepartsbiblioteker. Til lokal udvikling: `python -m http.server 8000` og åbn http://localhost:8000. Åbn ikke index.html direkte som file://, da moduler og service worker kræver en server. GitHub Pages giver HTTPS. API-format er dokumenteret, men liveforbindelse og CORS fra GitHub Pages skal bekræftes efter publicering; testmiljøet har ikke ekstern netadgang. Prognosen er ikke valideret mod fremtidige spotpriser. Ved API-ændringer kan det være nødvendigt at rette `app.js`.
