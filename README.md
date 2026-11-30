# Avinet julekalender 2026

Kalenderen publiseres automatisk til GitHub Pages fra et **offentlig** repo.
Lukene ligger kryptert i `luker/*.html.enc`, så ingen kan lese dem i repoet.
Hver natt kl. 00.01 norsk tid dekrypterer en GitHub Actions-jobb lukene som skal være åpne,
og legger dem ut på nettsiden. Nøkkelen ligger bare som en hemmelighet i repoet (`LUKE_NOKKEL`).

## Innhold
- `site/index.html` – selve kalendersiden
- `luker/01.html.enc` … `luker/24.html.enc` – krypterte luker
- `.github/workflows/publiser.yml` – jobben som publiserer dagens luker

## Oppsett (én gang)
1. Lag et nytt **offentlig** repo, for eksempel `julekalender`.
2. Last opp alle filene, også den skjulte mappen `.github`.
3. Gå til **Settings → Secrets and variables → Actions → New repository secret**.
   Navn: `LUKE_NOKKEL`. Verdi: nøkkelen du har fått i chatten.
4. Gå til **Settings → Pages** og velg **Source: GitHub Actions**.
5. Gå til **Actions**, velg «Publiser julekalender» og trykk **Run workflow**.
6. Lenken til kalenderen står under **Settings → Pages**.

## Daglig drift
Ingenting. Jobben kjører kl. 00.01 hver natt fra 1. til 24. desember. GitHub kan av og til
starte planlagte jobber noen minutter for sent. Vil du publisere med en gang, trykk **Run workflow**.

## Endre en luke
Be om en ny kryptert fil for luken, bytt ut `luker/NN.html.enc` og trykk **Run workflow**.

Ikke legg nøkkelen i repoet, i commit-meldinger eller i en issue.
