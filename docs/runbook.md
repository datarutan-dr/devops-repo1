docs/runbook.md
- Runbook
- Deploy: (how a change gets to Azure, the commands, how you see it worked)
- Roll back: (what you do when a deploy breaks the app)
- Logs: (where they are, how to open them)
- Last tested (date, and that it worked)



NAME=fredrikr
RESOURCE_GROUP=FredrikRutqvist
LOCATION=swedencentral
PLAN_NAME=asp-waypoint-$NAME
PLAN_SKU="${PLAN_SKU:-P0v3}"
##B1
APP_NAME=app-waypoint-$NAME
RUNTIME="NODE:24-lts"
IDENTITY_NAME=id-waypoint-pipeline-$NAME

ECHO "===> 1. The plan and the web app, in $RESOURCE_GROUP"
az appservice plan create \
  --name "$PLAN_NAME" \
  --resource-group "$RESOURCE_GROUP" \
  --location "$LOCATION" \
  --sku "$PLAN_SKU" \
  --is-linux \
  --query  provisioningState \
  --output tsv

  az webapp create \
    --name "$APP_NAME" \
    --resource-group "$RESOURCE_GROUP" \
    --plan "$PLAN_NAME" \
    --runtime "$RUNTIME" \
    --query defaultHostName \
    --output tsv

export MSYS_NO_PATHCONV=1

for ROLE_ID in $(az role assignment list \
  --resource-group "$RESOURCE_GROUP" \
  --query "[?principalType=='ServicePrincipal'].id" \
  --output tsv | tr -d '\r'); do
  az role assignment delete --ids "$ROLE_ID"
done

SUBJECT_PREFIX=$(gh api "repos/{owner}/{repo}/actions/oidc/customization/sub" --jq .sub_claim_prefix)

az deployment group create \
  --resource-group "$RESOURCE_GROUP" \
  --template-file infra/identity.bicep \
  --parameters identityName="$IDENTITY_NAME" subjectPrefix="$SUBJECT_PREFIX" \
  --query properties.outputs.clientId.value \
  --output tsv

  gh secret list
gh variable list

====
====

START

modul 5

Skapa appen igen

NAME=fredrikr
RESOURCE_GROUP=$(az group list --query "[0].name" --output tsv)
PLAN_NAME=asp-waypoint-$NAME
PLAN_SKU=B1
RUNTIME="NODE:24-lts"
APP_NAME=app-waypoint-$NAME


$ az appservice plan create \
  --name "$PLAN_NAME" \
  --resource-group "$RESOURCE_GROUP" \
  --is-linux \
  --sku "$PLAN_SKU" \
  --query provisioningState \
  --output tsv

ut:
Creating App Service Plan 'asp-waypoint-fredrikr' (Linux, SKU: B1).
Succeeded


Fredrik Rutqvist@DESKTOP-IH73OSA MINGW64 /c/devops/devops-repo1 (main)

$ az webapp create \
  --name "$APP_NAME" \
  --resource-group "$RESOURCE_GROUP" \
  --plan "$PLAN_NAME" \
  --runtime "$RUNTIME" \
  --query defaultHostName \
  --output tsv

Webapp 'app-waypoint-fredrikr' created. Deploy your code with: az webapp deploy
Tip: run 'az webapp troubleshoot config --name app-waypoint-fredrikr --resource-group FredrikRutqvist --report' to validate app configuration and see recent runtime errors.
Tip: run 'az webapp troubleshoot status --name app-waypoint-fredrikr --resource-group FredrikRutqvist' to see per-instance runtime status and recent startup summary.
app-waypoint-fredrikr.azurewebsites.net


az webapp config appsettings set \
  --name "$APP_NAME" \
  --resource-group "$RESOURCE_GROUP" \
  --settings SCM_DO_BUILD_DURING_DEPLOYMENT=true \
  --query "[].name" \
  --output tsv

ut: SCM_DO_BUILD_DURING_DEPLOYMENT



====
$ mkdir -p artifacts
git archive \
  --format=zip \
  --output=artifacts/app.zip \
  HEAD package.json package-lock.json src

az webapp deploy \
  --name "$APP_NAME" \
  --resource-group "$RESOURCE_GROUP" \
  --src-path artifacts/app.zip \
  --type zip \
  --query properties.status \
  --output tsv

ut:


Note: 'az webapp deploy' does not run build automation (dependency installation, compilation, etc.) by default for Linux web apps. If your package is not pre-built, set the app setting SCM_DO_BUILD_DURING_DEPLOYMENT=true to enable builds during deployment.
Initiating deployment
Deploying from local path: artifacts/app.zip
Warming up Kudu before deployment.
Warmed up Kudu instance successfully.
Polling the status of sync deployment. Start Time: 2026-12-07 11:53:16.790190+00:00 UTC
Status: Build successful. Time: 1(s)
Status: Site started successfully. Time: 16(s)
Tip: run 'az webapp troubleshoot status --name app-waypoint-fredrikr --resource-group FredrikRutqvist' to see per-instance runtime status and recent startup summary.
Deployment has completed successfully
You can visit your app at: http://app-waypoint-fredrikr.azurewebsites.net
RuntimeSuccessful


======
sätt variablerna

NAME=fredrikr
RESOURCE_GROUP=$(az group list --query "[0].name" --output tsv)
APP_NAME=app-waypoint-$NAME
APP_URL="https://$(az webapp show \
  --name "$APP_NAME" \
  --resource-group "$RESOURCE_GROUP" \
  --query defaultHostName \
  --output tsv)"

skriver inte ut något

kontrollera
./scripts/health-check.sh "$APP_URL/health"

====

kontroll inloggad:
gh auth status




