<img width="471" height="107" alt="image" src="https://github.com/user-attachments/assets/3768086a-0b0a-4d31-a9f3-0c0a15659cd8" />

# Inhoud

# Inhoudstafel

* [Inleiding](#inleiding)
  - Wat is Docker?
  - Waarom Docker gebruiken?
  - Containers vs Virtual Machines
  - Voordelen van Docker
  - Historische context
  - Huidige toepassingen

* [Installatie](#installatie)
  - Installeren van Docker Desktop
  - Installeren van WSL
  - Verifiëren van Docker

* [Docker Commando’s](#docker-commandos)
  - docker pull
  - docker run
  - docker ps
  - docker stop
  - docker build
  - docker images

* [Dockerfile](#dockerfile)
  - Wat is een Dockerfile?
  - Voorbeeld Dockerfile
  - Uitleg van instructies (FROM, WORKDIR, COPY, RUN, EXPOSE, CMD)

* [Docker Compose](#docker-compose)
  - Wat is Docker Compose?
  - Voorbeeld docker-compose.yml
  - Services uitleg (web, database)
  - Docker Compose commando’s (up, down, logs, restart)

* [Conclusie](#conclusie)



# Inleiding

# Wat is Docker?

Docker is een open-source platform waarmee ontwikkelaars applicaties kunnen verpakken, distribueren en uitvoeren in zogenaamde containers.

Een container bevat:

* de applicatiecode
* libraries
* configuraties

Hierdoor werkt een applicatie overal hetzelfde bijvoorbeeld:

* lokaal
* op servers
* in de cloud
* in productieomgevingen

Docker gebruikt OS-level virtualisatie waardoor containers veel lichter zijn dan virtual machines.


# Waarom gebruiken we Docker?

Docker vereenvoudigt softwareontwikkeling en deployment.

Het lost het vaak voorkomend probleem op namelijk:


"It works on my machine"


Belangrijke voordelen:

* consistente werkomgeving
* snelle deployments
* eenvoudig schalen van applicaties
* betere samenwerking tussen developers


# Containers vs Virtual Machines

## Virtual Machines

Virtual Machines bevatten:

* een volledig besturingssysteem
* eigen Kernel
* systeemresources

Nadelen:

* trager
* zwaarder
* meer geheugenverbruik


## Containers

Containers:

* delen de kernel van het host-systeem
* zijn lichter
* starten sneller op

Voordelen:

* sneller
* efficiënter
* minder resourcegebruik


# Voordelen van Docker

## Portability

Containers draaien identiek op elke machine.

## Consistency

Geen verschillen meer tussen development, testing en productie.

## Snelheid

Containers starten in enkele seconden.


# Historische context

Docker werd uitgebracht in 2013 door Docker Inc.

Het bouwde voort op Linux technologieën zoals:

* namespaces
* cgroups

Docker groeide uit tot een standaard binnen:

* DevOps
* cloud-native development
* microservices


# Huidige toepassingen

## Webapplicaties

Frontend en backend services draaien in aparte containers.

## Microservices

Elke service draait geïsoleerd in een eigen container.

## CI/CD pipelines

Docker wordt gebruikt in:

* Jenkins
* GitHub Actions
* GitLab CI/CD


# Installatie

# Installeren van Docker Desktop

## Stap 1

Ga naar:

```text id="2"
https://www.docker.com/products/docker-desktop/
```

Download Docker Desktop voor jouw besturingssysteem.

<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/85d02dea-a5bf-4c16-aa7e-83652a949382" />


## Stap 2

Dubbelklik op het gedownloade installatiebestand.

<img width="600" height="300" alt="image" src="https://github.com/user-attachments/assets/160a3385-767f-46bd-bf39-8125f6386b0b" />



## Stap 3

Wanneer Windows toestemming vraagt, klik op:

```text id="3"
Ja
```

of

```text id="4"
Toestaan
```

<img width="600" height="580" alt="image" src="https://github.com/user-attachments/assets/6465f1a9-1fe6-460d-bdc4-c9765bfa118c" />



## Stap 4

Kies of je een snelkoppeling wil aanmaken en klik op:

```text id="5"
OK
```

<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/23580337-e2b5-40d5-b098-f71cb575e90f" />



## Stap 5

Docker Desktop wordt nu geïnstalleerd.

<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/13a96af9-930d-4f74-8bd3-f1a1210ab759" />



## Stap 6

Wanneer deze melding verschijnt is Docker succesvol geïnstalleerd.

<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/1844ed9c-9d23-46ae-9cec-2bca12a4edcc" />



## Stap 7

Herstart de computer.

<img width="636" height="62" alt="image" src="https://github.com/user-attachments/assets/28891227-a035-4883-b36e-2ab4c5c4c61c" />



# Installeren van WSL

Open CMD of PowerShell en voer uit:

```powershell id="6"
wsl --install
```

<img width="600" height="200" alt="image" src="https://github.com/user-attachments/assets/84bd17ae-1939-4466-956c-6ba6a094007b" />



# Verifiëren van Docker

## Docker versie controleren

```powershell id="7"
docker --version
```

Voorbeeld output:

```text id="8"
Docker version 29.4.1, build 055a478
```

<img width="600" height="300" alt="image" src="https://github.com/user-attachments/assets/8e04e0de-17db-4aa5-ba19-820e3138e0df" />



## WSL versie controleren

```powershell id="9"
wsl --version
```

Voorbeeld output:

```text id="10"
WSL-versie: 2.6.3.0
```

<img width="600" height="500" alt="image" src="https://github.com/user-attachments/assets/299c2221-c7eb-40ad-8648-61ed6a07f275" />



# Docker Commandos

# docker pull

Downloadt een image van Docker Hub.

```bash id="11"
docker pull nginx
```
<img width="900" height="400" alt="image" src="https://github.com/user-attachments/assets/42206a7c-33ec-4ec5-b569-18b39b22b4ca" />




# docker run

Start een container op basis van een image.

```bash id="12"
docker run nginx
```

<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/538aeb32-940f-4adb-8a73-deb342537f20" />



# docker ps

Toont actieve containers.

```bash id="13"
docker ps
```
<img width="900" height="100" alt="image" src="https://github.com/user-attachments/assets/ddf24125-7ff7-4608-92d0-bf37a6b23d9d" />



# docker stop

Stopt een actieve container.

```bash id="14"
docker stop containernaam
```
<img width="996" height="98" alt="image" src="https://github.com/user-attachments/assets/cde61f64-ad71-4320-8a00-df31a2eeaf93" />



# docker build

Bouwt een image op basis van een Dockerfile.

```bash id="15"
docker build -t mijn-image .
```
<img width="900" height="450" alt="image" src="https://github.com/user-attachments/assets/7a37f1ce-935c-46d6-a405-3868d2852cec" />

# docker images

Toont alle lokale Docker images.

```bash id="16"
docker images
```
<img width="900" height="60" alt="image" src="https://github.com/user-attachments/assets/408c434d-ad0f-4ca8-84d5-a58b2a11c8a6" />


# Dockerfile

# Wat is een Dockerfile?

Een Dockerfile is een tekstbestand met instructies om automatisch een Docker image op te bouwen.

Het beschrijft:

* welke base image gebruikt wordt
* welke bestanden toegevoegd worden
* welke commando’s uitgevoerd moeten worden


# Voorbeeld van een Dockerfile

```dockerfile id="17"
FROM node:18

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

EXPOSE 3000

CMD ["npm", "start"]
```



# Uitleg van elke regel

## FROM

```dockerfile id="18"
FROM node:18
```

Gebruikt Node.js versie 18 als basisimage.


## WORKDIR

```dockerfile id="19"
WORKDIR /app
```

Stelt de werkmap in binnen de container.


## COPY

```dockerfile id="20"
COPY package*.json ./
```

Kopieert package bestanden naar de container.


## RUN

```dockerfile id="21"
RUN npm install
```

Installeert dependencies.


## COPY

```dockerfile id="22"
COPY . .
```

Kopieert alle projectbestanden.


## EXPOSE

```dockerfile id="23"
EXPOSE 3000
```

Opent poort 3000.


## CMD

```dockerfile id="24"
CMD ["npm", "start"]
```

Start de applicatie.


# Docker Compose

# Wat is Docker Compose?

Docker Compose is een tool waarmee je meerdere containers tegelijk kan beheren via één configuratiebestand.

Het gebruikt een bestand genaamd:

```text id="25"
docker-compose.yml
```

Compose wordt gebruikt om:

* databanken
* webservers
* backend services
* volledige applicaties

eenvoudig samen op te starten.


# Voorbeeld Docker Compose bestand

```yaml id="26"
version: '3.9'

services:

  web:
    image: nginx
    ports:
      - "8080:80"

  database:
    image: mysql
    environment:
      MYSQL_ROOT_PASSWORD: root
```


# Wat maakt dit bestand aan?

## Web service

```yaml id="27"
web:
  image: nginx
```

Start een Nginx webserver.


## Poorten

```yaml id="28"
ports:
  - "8080:80"
```

Verbindt poort 8080 van de computer met poort 80 van de container.


## Database service

```yaml id="29"
database:
  image: mysql
```

Start een MySQL databank.


## Environment variables

```yaml id="30"
environment:
  MYSQL_ROOT_PASSWORD: root
```

Stelt het root wachtwoord in.


# Docker Compose commando’s

## Containers starten

```bash id="31"
docker compose up -d
```


## Containers stoppen

```bash id="32"
docker compose down
```


## Logs bekijken

```bash id="33"
docker compose logs
```


## Containers herstarten

```bash id="34"
docker compose restart
```


# Conclusie

Docker maakt het eenvoudiger om applicaties consistent en efficiënt te ontwikkelen, testen en deployen.

Dankzij:

* containers
* Dockerfiles
* Docker Compose

