# Runbook

Waypoint, en tjänst för att förkorta länkar, körs i Azure App Service under namnet `app-waypoint-fredrikr`, i resursgruppen `FredrikRutqvist`.
Adressen är https://app-waypoint-fredrikr.azurewebsites.net.

## Deploy

Pusha till `main`. Pipelinen bygger, testar och driftsätter. Driftsättningen har lyckats när körningen är grön under fliken "Actions" på GitHub och `/health` visar den nya versionen.

## Rollback

Gå till "Actions" på GitHub, öppna den senaste lyckade körningen (innan den felaktiga) och välj "Re-run all jobs". Återställningen har lyckats när `/health` visar den tidigare versionen.

“Actions” på GitHub

Har denna version igång: "Actions" på GitHub\
“lagt till baka till 1.1.0 app.js “ 1.1.0

Kör “Re-run all jobs” på Action workflow:  \
“lagt till push i deploy-app-service-pipeline, tagit bort push i deplo…”  1.3.0  \
Efter att den kört igenom och fått deploy grön så visar hemsidan version 1.3.0

app-waypoint-fredrikr.azurewebsites.net/health  \
{  \
  "status": "healthy",  \
  "version": "1.3.0",  \
  "commit": "887c93a4fba3ebf52581829e95f4ca42e8ae2b29"  \
}

Rullar tillbaka till workflow  via GitHub Actions “Re-run all jobs” på  \
“lagt till baka till 1.1.0 app.js “ 1.1.0  \
Då får hemsidanversion 1.1.0  \
app-waypoint-fredrikr.azurewebsites.net/health  \
{  \
  "status": "healthy",  \
  "version": "1.1.0",  \
  "commit": "7a40e925e61b6eb7653d9d2ada0f9f5d85f3b9aa"  \
}







## Logs

Azure-portalen: välj aktuell App i App Service \
Scrolla ner till "Monitoring" och välj "Log stream"

12:44:39.720	Application	Info	app-waypoint-fredrikr GET / 200\
12:44:40.008	Application	Info	app-waypoint-fredrikr GET /favicon.ico 404\
12:44:53.191	Application	Info	app-waypoint-fredrikr GET /health 200\
12:47:04.062	Application	Info	app-waypoint-fredrikr GET / 200

Ibland får man GET / 304 fet beror på att server eller webbläsare inte förstår \
att filen har uppdaterats, eller att ett mellanlager (cach) håller kvar den gamla filen.


## Last tested

2026-12-08: Driftsatt enligt stegen ovan, det fungerade.

## Evidence

Återställdes den 2026-12-08 genom att en tidigare körning startades om via "Actions" "Re-run all jobs" .\
Därefter visade `/health` version 1.1.0.



