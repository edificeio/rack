# À propos de l'application rack

- Licence : [AGPL v3](http://www.gnu.org/licenses/agpl.txt) - Copyright Edifice
- Financeur(s) : Edifice
- Développeur(s) : Edifice
- Description : this application allows users to send documents to one another, in a different way then using the workspace app.

## Structure

Le dépôt est un monorepo pnpm (pnpm 10, Node >= 22.16.0) :

- `backend/` : module Vert.x (Maven), avec son propre `build.sh` (`init`, `clean`, `install`, `test`, `watch`, `publish`) ;
- `frontend/` : application Vite ;
- `client/rest` : client REST TypeScript.

## Build

```
./build.sh init                     # récupère edifice-cli
./build.sh build                    # pnpm clean, install, build:prod (front copié dans backend/src/main/resources)
cd backend && ./build.sh init clean install
```

## Setup

La configuration de référence est `backend/deployment/rack/conf.json.template`. Dans le springboard, ajouter un module de la forme :<br>
_(you **might** want to change certain fields like port n° & mode)_

```
"name": "fr.wseduc~rack~${rackVersion}",
"config": {
    "main" : "fr.wseduc.rack.Rack",
    "port" : 8031,
    "app-name" : "Rack",
    "app-address" : "/rack",
    "app-icon" : "rack-large",
    "app-type" : "END_USER",
    "app-displayName" : "Rack",
    "mode": "dev",
    "integration-mode" : "HTTP",
    "app-registry.port" : 8012,
    "entcore.port" : 8009,
    "auto-redeploy": false
}
```

**Optional :**

`alertStorage` : value in percent, threshold at which the user will be notified when free space is low (default : 80)<br>
`image-resizer-address` : image resizer module bus address (default : "wse.image.resizer")<br>
