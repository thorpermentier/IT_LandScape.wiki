
<img width="318" height="159" alt="image" src="https://github.com/user-attachments/assets/d6341402-ef24-4267-bfa0-a8507d564318" />


# Inleiding tot CI/CD

## Wat is CI/CD?

CI/CD staat voor:

* **Continuous Integration (CI)**
* **Continuous Delivery / Deployment (CD)**

CI/CD is een methode waarbij code automatisch:

* getest
* gebouwd
* gedeployed wordt

Dit gebeurt via automatische pipelines.


# Continuous Integration (CI)

Bij Continuous Integration wordt nieuwe code automatisch gecontroleerd wanneer een developer wijzigingen pusht naar GitHub.

Voorbeelden:

* automatische builds
* automatische tests
* dependency checks


# Continuous Delivery / Deployment (CD)

Bij Continuous Delivery of Deployment wordt de applicatie automatisch:

* verpakt
* gepubliceerd
* gedeployed

In deze opdracht publiceren we automatisch een Docker image naar GitHub Packages.


# Voordelen van CI/CD

## Snellere development

Automatische processen besparen tijd.


## Minder fouten

Fouten worden sneller opgespoord.


## Automatische deployments

Nieuwe versies worden automatisch gepubliceerd.


## Betere samenwerking

Iedere developer werkt met dezelfde pipeline.


## Consistente builds

Elke build gebeurt op exact dezelfde manier.

# Projectoverzicht

Voor deze opdracht heb ik:

* een bestaande Node.js voorbeeldapplicatie gebruikt
* een Docker image gemaakt
* fouten opgelost tijdens Docker build (o.a. start script + uuid error)
* GitHub Actions pipeline opgezet
* automatisch Docker images gepubliceerd naar GitHub Container Registry

# Applicatie voorbereiden




# Applicatie toevoegen

Voor deze opdracht gebruikte ik de https://docs.docker.com/get-started/02_our_app/ applicatie.

Bestandsstructuur:


<img width="500" height="1001" alt="image" src="https://github.com/user-attachments/assets/16954c4a-a063-4adb-bd9c-864234bb4148" />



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


# Voorbeeld package.json

<img width="1000" height="750" alt="image" src="https://github.com/user-attachments/assets/6bb6074f-140d-4968-afc5-8fd7928d554d" />



# Docker image bouwen
<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/8659ffdc-dd5e-4de4-83fb-2998552414dc" />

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
<img width="1000" height="350" alt="image" src="https://github.com/user-attachments/assets/459f7b4d-7a60-42d9-9f92-a984c42641f4" />


# Uitleg Dockerfile

## FROM

Gebruikt Node.js versie 18.


## WORKDIR

Maakt de werkdirectory `/app`.


## COPY

Kopieert bestanden naar de container.


## RUN npm install

Installeert dependencies.


## EXPOSE

Opent poort 3000.


## CMD

Start de Node.js server.


# GitHub Actions pipeline

# Wat is GitHub Actions?

GitHub Actions is een CI/CD platform geïntegreerd in GitHub.

Het laat toe om:

* builds uit te voeren;
* tests te draaien;
* Docker images te bouwen;
* deployments automatisch uit te voeren.


# Workflow bestand maken

Maak volgende mapstructuur:

```text id="6"
.github/workflows/
```

Maak daarna het bestand:

```text id="7"
docker.yml
```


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
<img width="1000" height="600" alt="image" src="https://github.com/user-attachments/assets/90633161-d809-4c54-be88-469040d6f23a" />


# Workflow uitleg

## on: push

```yaml id="9"
on:
  push:
    branches:
      - main
```

De workflow start automatisch wanneer code gepusht wordt naar de main branch.

## actions/checkout

<img width="1000" height="400" alt="image" src="https://github.com/user-attachments/assets/9e24430a-c51c-4c81-98b4-3083e0acd1be" />


Downloadt de repository tijdens de workflow.


## docker/login-action

```yaml id="11"
uses: docker/login-action@v3
```

Logt in op GitHub Container Registry.


## docker/build-push-action

```yaml id="12"
uses: docker/build-push-action@v5
```

Bouwt de Docker image en publiceert deze automatisch.


# GitHub Container Registry

# Wat is GHCR?

GHCR staat voor:

```text id="13"
GitHub Container Registry
```

Hier worden Docker images opgeslagen.

De image wordt automatisch gepubliceerd na elke push.


# Image bekijken

Ga naar:

```text id="14"
GitHub Repository → Packages
```


Daar zie je de gepubliceerde Docker image.

<img width="1000" height="450" alt="image" src="https://github.com/user-attachments/assets/47d573d3-ecc8-48fa-a167-91a447f8da2a" />
# Workflow triggeren

Wanneer een bestand aangepast wordt:

```text id="15"
git add .
git commit -m "Nieuwe update"
git push
```

zal GitHub Actions automatisch:

* de workflow starten
* de Docker image rebuilden
* een nieuwe image publiceren


# Problemen en oplossingen

# Probleem: workflow faalt

Controleer:

* YAML syntax;
* Dockerfile;
* GitHub permissions.


# Probleem: image wordt niet gepubliceerd

Controleer:

```yaml id="17"
packages: write
```

in de workflow permissions.

# Probleem: Docker build mislukt

Controleer:

* package.json
* Dockerfile
* dependencies

Gebruik eventueel:

```bash id="18"
docker build .
```

lokaal om fouten te testen.


# Handige bronnen

## Docker documentatie

* https://docs.docker.com/

## GitHub Actions documentatie

* https://docs.github.com/en/actions

## Docker GitHub Actions

* https://github.com/docker/build-push-action

## GitHub Container Registry

* https://docs.github.com/en/packages


# Conclusie

Met GitHub Actions kon ik een automatische CI/CD pipeline opzetten die:

* Docker images bouwt
* images publiceert
* automatisch triggert bij wijzigingen in de repository

CI/CD zorgt voor:

* snellere development
* betrouwbaardere deployments
* consistente builds
* efficiëntere samenwerking

Docker en GitHub Actions vormen samen een krachtige oplossing voor moderne softwareontwikkeling.