# Incident report

### Sammanfattning: 2 incidenter efter varandra.

incidenter 1
=====================================

2026-11-04 kl 14.29

Projekt / repo: devops-repo1

Fil: .github/workflows/infra-deploy-pipeline.yml

Allvarlighetsgrad: Medel (Deploy-pipelinen blockerad)

Ansvarig:  datarutan-dr

### Vad hände?
Github Actions misslyckades med att starta arbetsflödet ‘Infra and Deploy Pipeline’
på grund av ett syntaxfel i YAML-filen. (`Invalid workflow file: You have an error in your yaml syntax on line 5`).

### Påverkan
Automatisk och manuell driftsättning (deploy) till `main` stoppades tills syntax felet åtgärdades.

### Åtgärd (Lösning) Lade till kolon efter `workflow_dispatch` i `.github/workflows/infra-deploy-pipeline.yml`:

 ```yaml
name: Infra and Deploy Pipeline

on:
workflow_dispatch:
push:
branches: [main]
```

### Hur undviker vi detta framöver?
- [ ] Validera YAML-filer (t.ex. med ett tillägg i kod redigeraren) innan push till `main`.
- [ ] Använd Pull Requests med statuskontroller innan ändringar i `.github/workflows/` slås ihop.




incidenter 2
========================================

2026-11-04 kl 14.34

Projekt / repo: devops-repo1

Fil: .scripts/deploy-app-service.sh

Allvarlighetsgrad: Medel (Deploy misslyckades, ingen ny kod kom ut)

Ansvarig:  datarutan-dr



### Vad hände?
Driftsättningen till Azure App Service misslyckades med felkoden `ResourceNotFound` (exit code 3). Azure kunde inte hitta webbappen under den angivna resursgruppen
`app-waypoint-fredrikf` i `FredrikRutqvist`



### Orsak
Felaktiga värden eller felstavning i miljövariablerna `AZURE_RESOURCE_GROUP` i GitHub Secrets/Variables, alternativt att resursen ännu inte har skapats i rätt prenumeration (Subscription).

### Påverkan
Den senaste versionen av applikationen (commit `4b9ad59`) kunde inte driftsättas till Azure. Befintlig miljö påverkades inte.

### Åtgärd (Lösning)
- [ ] Kontrollera exakta namn på App Service och Resource Group i Azure-portalen.
- [ ] Uppdatera `AZURE_APP_NAME` och `AZURE_RESOURCE_GROUP` under **Settings > Secrets and variables > Actions** i GitHub.
- [ ] Ändrade till rätt namn på $AZURE_APP_NAME fredrikf , det rätta är fredrikr
- [ ] Kör om arbetsflödet.

### Hur undviker vi detta framöver?
- [ ] Säkerställ att infrastruktur-steget (som skapar App Service och Resource Group) har körts klart innan deploy-skriptet körs.
- [ ] Dubbelkolla namngivning i variabler vid uppsättning av nya miljöer.

