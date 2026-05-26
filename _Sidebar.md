# Docker, CMS, MongoDB & CI/CD Wiki

## Inhoud

### Deel 1 — Docker Basis
- [Inleiding tot Docker](Inleiding-tot-Docker)
  - Wat is Docker?
  - Waarom Docker gebruiken?
  - Historische context
  - Containers vs Virtual Machines
  - Praktische toepassingen

- [Installatie van Docker Desktop](Installatie-van-Docker-Desktop)
  - Systeemvereisten
  - Installatie op Windows
  - Installatie op Linux/macOS
  - Eigen screenshots
  - Eerste testcontainer uitvoeren

- [Docker 101 Tutorial](Docker-101-Tutorial)
  - Overzicht van de tutorial
  - Wat werd geleerd?
  - Belangrijkste concepten
  - Eigen bevindingen

- [Basiscommando’s](Basiscommandos)
  - docker pull
  - docker run
  - docker ps
  - docker stop
  - docker start
  - docker restart
  - docker rm
  - docker images
  - docker exec
  - docker logs
  - docker network
  - docker volume
  - Uitleg van opties
  - Voorbeelden via eigen terminal

- [Docker Networking](Docker-Networking)
  - Bridge netwerken
  - Custom networks
  - Communicatie tussen containers
  - Poorten publiceren

- [Docker Volumes](Docker-Volumes)
  - Persistente opslag
  - Volumes aanmaken
  - Volumes beheren
  - Waarom volumes belangrijk zijn

- [Dockerfile](Dockerfile)
  - Wat is een Dockerfile?
  - Structuur van een Dockerfile
  - Belangrijkste instructies
  - FROM
  - WORKDIR
  - COPY
  - RUN
  - EXPOSE
  - CMD
  - Voorbeeld Dockerfile
  - Stap-voor-stap uitleg

- [Docker Compose](Docker-Compose)
  - Wat is Docker Compose?
  - Waarom Compose gebruiken?
  - Structuur van een compose bestand
  - Services
  - Volumes
  - Networks
  - Environment variables
  - Voorbeeld docker-compose.yml
  - Containers opstarten en stoppen

---

### Deel 2 — CMS via Docker

- [Inleiding tot het gekozen CMS](Inleiding-tot-het-gekozen-CMS)
  - Welk CMS werd gekozen?
  - Waarom dit CMS?
  - Achterliggende programmeertaal
  - Belangrijkste functionaliteiten
  - Bekende websites die dit CMS gebruiken

- [CMS Installatie via Docker](CMS-Installatie-via-Docker)
  - Docker images gebruiken
  - Nodige containers
  - Database configureren
  - Docker Compose configuratie
  - Containers opstarten
  - Eigen screenshots
  - Troubleshooting & bronnen

- [CMS Structuur en Concepten](CMS-Structuur-en-Concepten)
  - Themes
  - Plugins/modules
  - Pagina’s
  - Content types
  - Media beheer
  - Gebruikersrollen

- [Mijn CV Website](Mijn-CV-Website)
  - Ontwerp van de pagina
  - Gebruikte content types
  - Gebruikte plugins/modules
  - Custom thema toevoegen
  - Pagina’s aanmaken
  - Eigen screenshots van elke stap
  - Eindresultaat

- [Bronnen en Hulp](Bronnen-en-Hulp)
  - Officiële documentatie
  - Tutorials
  - Community forums

---

### Deel 3 — MongoDB met Docker Compose

- [Inleiding tot MongoDB](Inleiding-tot-MongoDB)
  - Wat is MongoDB?
  - NoSQL databases
  - Verschil tussen SQL en NoSQL
  - Voordelen van MongoDB
  - Praktische toepassingen

- [MongoDB Installatie via Docker Compose](MongoDB-Installatie-via-Docker-Compose)
  - Docker Compose bestand
  - MongoDB container opstarten
  - Environment variables
  - Persistente opslag met volumes
  - Eigen screenshots

- [MongoDB Beheer](MongoDB-Beheer)
  - Containers beheren
  - docker ps
  - docker logs
  - docker exec
  - Database testen
  - Verbinden met Mongo Shell

- [MongoDB Beheerssoftware](MongoDB-Beheerssoftware)
  - Mongo Express installatie
  - Configuratie
  - Webinterface gebruiken
  - CRUD operaties uitvoeren
  - Eigen screenshots

- [Back-ups en Persistentie](Back-ups-en-Persistentie)
  - Docker volumes
  - Back-up maken
  - Back-up terugzetten
  - Data persistent houden
  - Basis schaalbaarheid

- [Voorbeeldbestanden](Voorbeeldbestanden)
  - docker-compose.yml
  - MongoDB configuraties
  - Handige commando’s

---

### Deel 4 — CI/CD met GitHub Actions

- [Inleiding tot CI/CD](Inleiding-tot-CICD)
  - Wat is CI/CD?
  - Continuous Integration
  - Continuous Delivery
  - Continuous Deployment
  - Voordelen van automatisatie

- [Basisapplicatie](Basisapplicatie)
  - Gekozen applicatie
  - Structuur van de applicatie
  - Dockerfile uitleg
  - Repository structuur

- [GitHub Repository](GitHub-Repository)
  - Repository aanmaken
  - Code uploaden
  - Git commando’s
  - Branches

- [GitHub Actions Pipeline](GitHub-Actions-Pipeline)
  - Workflow bestand uitleg
  - Trigger events
  - Build proces
  - Docker image builden
  - Pushen naar GitHub Container Registry
  - YAML configuratie
  - Eigen screenshots

- [Docker Image Publiceren](Docker-Image-Publiceren)
  - GitHub Packages
  - Image tags
  - Versiebeheer
  - Published packages bekijken

- [Pipeline Resultaten](Pipeline-Resultaten)
  - Succesvolle runs
  - Logs analyseren
  - Veelvoorkomende fouten
  - Troubleshooting

- [CI/CD Workflow Overzicht](CI-CD-Workflow-Overzicht)
  - Van code wijziging tot deployment
  - Automatische builds
  - Automatische updates

---

### Extra

- [Problemen en Oplossingen](Problemen-en-Oplossingen)
- [Handige Docker Tips](Handige-Docker-Tips)
- [Reflectie](Reflectie)
- [Besluit](Besluit)