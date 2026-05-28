# CI/CD met GitHub Actions en Docker

# Inhoud

* [[Inleiding tot CI/CD](#inleiding-tot-cicd)
* [[Voordelen van CI/CD](#voordelen-van-cicd)
* [[Projectoverzicht](https://chatgpt.com/c/6a17fd02-7ff0-83eb-b05e-cc3ca815c4d7#projectoverzicht)](#projectoverzicht)
* [[Applicatie voorbereiden](https://chatgpt.com/c/6a17fd02-7ff0-83eb-b05e-cc3ca815c4d7#applicatie-voorbereiden)](#applicatie-voorbereiden)
* [[Docker image bouwen](https://chatgpt.com/c/6a17fd02-7ff0-83eb-b05e-cc3ca815c4d7#docker-image-bouwen)](#docker-image-bouwen)
* [[GitHub Actions pipeline](https://chatgpt.com/c/6a17fd02-7ff0-83eb-b05e-cc3ca815c4d7#github-actions-pipeline)](#github-actions-pipeline)
* [[GitHub Container Registry](https://chatgpt.com/c/6a17fd02-7ff0-83eb-b05e-cc3ca815c4d7#github-container-registry)](#github-container-registry)
* [[Workflow uitleg](https://chatgpt.com/c/6a17fd02-7ff0-83eb-b05e-cc3ca815c4d7#workflow-uitleg)](#workflow-uitleg)
* [[Screenshots](https://chatgpt.com/c/6a17fd02-7ff0-83eb-b05e-cc3ca815c4d7#screenshots)](#screenshots)
* [[Problemen en oplossingen](https://chatgpt.com/c/6a17fd02-7ff0-83eb-b05e-cc3ca815c4d7#problemen-en-oplossingen)](#problemen-en-oplossingen)
* [[Conclusie](https://chatgpt.com/c/6a17fd02-7ff0-83eb-b05e-cc3ca815c4d7#conclusie)](#conclusie)

---

# Inleiding tot CI/CD

## Wat is CI/CD?

CI/CD staat voor:

* **Continuous Integration (CI)**
* **Continuous Delivery / Deployment (CD)**

CI/CD is een methode waarbij code automatisch:

* getest;
* gebouwd;
* gedeployed wordt.

Dit gebeurt via automatische pipelines.

---

# Continuous Integration (CI)

Bij Continuous Integration wordt nieuwe code automatisch gecontroleerd wanneer een developer wijzigingen pusht naar GitHub.

Voorbeelden:

* automatische builds;
* automatische tests;
* linting;
* dependency checks.

---

# Continuous Delivery / Deployment (CD)

Bij Continuous Delivery of Deployment wordt de applicatie automatisch:

* verpakt;
* gepubliceerd;
* gedeployed.

In deze opdracht publiceren we automatisch een Docker image naar GitHub Packages.

---

# Voordelen van CI/CD

## Snellere development

Automatische processen besparen tijd.

---

## Minder fouten

Fouten worden sneller opgespoord.

---

## Automatische deployments

Nieuwe versies worden automatisch gepubliceerd.

---

## Betere samenwerking

Iedere developer werkt met dezelfde pipeline.

---

## Consistente builds

Elke build gebeurt op exact dezelfde manier.

---

# Projectoverzicht

Voor deze opdracht heb ik:

* een eenvoudige Docker applicatie gebruikt;
* een Docker image gebouwd;
* GitHub Actions gebruikt;
* automatisch images gepubliceerd naar GitHub Container Registry.

---

# Applicatie voorbereiden

## Stap 1 — Nieuwe repository maken

Maak een nieuwe GitHub repository aan.

Voorbeeld:

```text id="1"
docker-cicd-project
```

---

# Stap 2 — Applicatie toevoegen

Voor deze opdracht gebruikte ik een eenvoudige Node.js applicatie.

Bestandsstructuur:

```text id="2"
docker-cicd-project/
│
├── Dockerfile
├── package.json
├── server.js
└── .github/
    └── workflows/
        └── docker.yml
```

---

# Voorbeeld server.js

```javascript id="3"
const express = require('express');

const app = express();

app.get('/', (req, res) => {
  res.send('CI/CD werkt succesvol!');
});

app.listen(3000, () => {
  console.log('Server draait op poort 3000');
});
```

---

# Voorbeeld package.json

```json id="4"
{
  "name": "docker-cicd-project",
  "version": "1.0.0",
  "main": "server.js",
  "dependencies": {
    "express": "^4.18.2"
  }
}
```

---

# Docker image bouwen

# Dockerfile

```dockerfile id="5"
FROM node:18

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

EXPOSE 3000

CMD ["node", "server.js"]
```

---

# Uitleg Dockerfile

## FROM

Gebruikt Node.js versie 18.

---

## WORKDIR

Maakt de werkdirectory `/app`.

---

## COPY

Kopieert bestanden naar de container.

---

## RUN npm install

Installeert dependencies.

---

## EXPOSE

Opent poort 3000.

---

## CMD

Start de Node.js server.

---

# GitHub Actions pipeline

# Wat is GitHub Actions?

GitHub Actions is een CI/CD platform geïntegreerd in GitHub.

Het laat toe om:

* builds uit te voeren;
* tests te draaien;
* Docker images te bouwen;
* deployments automatisch uit te voeren.

---

# Workflow bestand maken

Maak volgende mapstructuur:

```text id="6"
.github/workflows/
```

Maak daarna het bestand:

```text id="7"
docker.yml
```

---

# GitHub Actions workflow

```yaml id="8"
name: Docker CI/CD

on:
  push:
    branches:
      - main

jobs:

  build-and-push:

    runs-on: ubuntu-latest

    permissions:
      contents: read
      packages: write

    steps:

      - name: Repository clonen
        uses: actions/checkout@v4

      - name: Inloggen op GitHub Container Registry
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Docker metadata ophalen
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ghcr.io/${{ github.repository }}

      - name: Docker image builden en pushen
        uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: ghcr.io/${{ github.repository }}:latest
```

---

# Workflow uitleg

## on: push

```yaml id="9"
on:
  push:
    branches:
      - main
```

De workflow start automatisch wanneer code gepusht wordt naar de main branch.

---

## actions/checkout

```yaml id="10"
uses: actions/checkout@v4
```

Downloadt de repository tijdens de workflow.

---

## docker/login-action

```yaml id="11"
uses: docker/login-action@v3
```

Logt in op GitHub Container Registry.

---

## docker/build-push-action

```yaml id="12"
uses: docker/build-push-action@v5
```

Bouwt de Docker image en publiceert deze automatisch.

---

# GitHub Container Registry

# Wat is GHCR?

GHCR staat voor:

```text id="13"
GitHub Container Registry
```

Hier worden Docker images opgeslagen.

De image wordt automatisch gepubliceerd na elke push.

---

# Image bekijken

Ga naar:

```text id="14"
GitHub Repository → Packages
```

Daar zie je de gepubliceerde Docker image.

---

# Workflow triggeren

Wanneer een bestand aangepast wordt:

```text id="15"
git add .
git commit -m "Nieuwe update"
git push
```

zal GitHub Actions automatisch:

* de workflow starten;
* de Docker image rebuilden;
* een nieuwe image publiceren.

---

# Screenshots

Voeg screenshots toe van:

* GitHub repository;
* workflow bestand;
* succesvolle GitHub Action;
* gepubliceerde package;
* Docker image in GHCR.

Voorbeeld:

```markdown id="16"
![GitHub Actions succesvol](images/github-actions-success.png)
```

---

# Problemen en oplossingen

# Probleem: workflow faalt

Controleer:

* YAML syntax;
* Dockerfile;
* GitHub permissions.

---

# Probleem: image wordt niet gepubliceerd

Controleer:

```yaml id="17"
packages: write
```

in de workflow permissions.

---

# Probleem: Docker build mislukt

Controleer:

* package.json;
* Dockerfile;
* dependencies.

Gebruik eventueel:

```bash id="18"
docker build .
```

lokaal om fouten te testen.

---

# Handige bronnen

## Docker documentatie

* https://docs.docker.com/

## GitHub Actions documentatie

* https://docs.github.com/en/actions

## Docker GitHub Actions

* https://github.com/docker/build-push-action

## GitHub Container Registry

* https://docs.github.com/en/packages

---

# Conclusie

Met GitHub Actions kon ik een automatische CI/CD pipeline opzetten die:

* Docker images bouwt;
* images publiceert;
* automatisch triggert bij wijzigingen in de repository.

CI/CD zorgt voor:

* snellere development;
* betrouwbaardere deployments;
* consistente builds;
* efficiëntere samenwerking.

Docker en GitHub Actions vormen samen een krachtige oplossing voor moderne softwareontwikkeling.