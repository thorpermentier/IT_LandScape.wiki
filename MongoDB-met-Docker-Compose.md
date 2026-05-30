
<img width="389" height="129" alt="image" src="https://github.com/user-attachments/assets/f95a7ab7-b6dd-4f48-b356-ecb262b11878" />

# Inleiding tot MongoDB

## Wat is MongoDB?

MongoDB is een **NoSQL database** die gegevens opslaat in de vorm van documenten in plaats van tabellen.

In tegenstelling tot relationele databanken zoals MySQL gebruikt MongoDB een flexibele structuur gebaseerd op JSON-documenten.

MongoDB is ontwikkeld voor:

* hoge prestaties
* schaalbaarheid
* flexibiliteit
* moderne webapplicaties


# Voordelen van een NoSQL database

MongoDB biedt verschillende voordelen:

## Flexibele datastructuur

Gegevens hoeven niet in vaste tabellen te staan.

## Hoge schaalbaarheid

MongoDB kan gemakkelijk opgeschaald worden over meerdere servers.

## Snelle prestaties

MongoDB is geoptimaliseerd voor snelle lees- en schrijfbewerkingen.

## Geschikt voor moderne applicaties

Ideaal voor:

* webapplicaties
* realtime systemen
* cloud toepassingen
* big data


# Praktische toepassingen van MongoDB

MongoDB wordt vaak gebruikt voor:

* sociale media platformen
* e-commerce websites
* gaming applicaties
* IoT systemen
* mobiele applicaties
* content management systemen

Bekende bedrijven die MongoDB gebruiken:

* Uber
* eBay
* Adobe
* Google


# MongoDB opzetten met Docker Compose

## Vereisten

Voor deze opdracht heb je nodig:

* Docker Desktop
* Docker Compose
* GitHub account


# Stap 1 — Maak een projectmap

Maak eerst een nieuwe map aan:

```bash id="1k4r5s"
mkdir mongodb-docker
cd mongodb-docker
```


# Stap 2 — Maak een docker-compose.yml bestand

Maak een bestand aan met de naam:

```bash id="2f9gh7"
docker-compose.yml
```

Voeg onderstaande configuratie toe:

```yaml id="4u8tr1"
version: '3.9'

services:

  mongodb:
    image: mongo:latest
    container_name: mongodb_container
    restart: always

    environment:
      MONGO_INITDB_ROOT_USERNAME: admin
      MONGO_INITDB_ROOT_PASSWORD: admin123

    ports:
      - "27017:27017"

    volumes:
      - mongodb_data:/data/db

  mongo-express:
    image: mongo-express:latest
    container_name: mongo_express
    restart: always

    ports:
      - "8081:8081"

    environment:
      ME_CONFIG_MONGODB_ADMINUSERNAME: admin
      ME_CONFIG_MONGODB_ADMINPASSWORD: admin123
      ME_CONFIG_MONGODB_SERVER: mongodb

    depends_on:
      - mongodb

volumes:
  mongodb_data:
```


# Stap 3 — Start de containers

Voer volgend commando uit:

```bash id="6j3l0p"
docker compose up -d
```
<img width="1000" height="250" alt="image" src="https://github.com/user-attachments/assets/2f66b611-73d0-4739-991e-32f9ec1ac89d" />

Docker zal nu:

* een MongoDB database starten
* een Mongo Express beheerinterface starten

<img width="1000" height="275" alt="image" src="https://github.com/user-attachments/assets/5cd704ef-df3c-422c-9327-a8d229819358" />


# Stap 4 — Controleer de actieve containers

Gebruik:

```bash id="9x2m5v"
docker ps
```

Je zou volgende containers moeten zien:

* mongodb_container
* mongo_express
<img width="1000" height="200" alt="image" src="https://github.com/user-attachments/assets/431c9f23-3d8b-49d1-a833-e9aa5f7bb8c1" />


# Stap 5 — Open Mongo Express

Ga naar:

```text id="7t5s9d"
http://localhost:8081
```

Vul het wachtwoord en login in die ingesteld staat in de .yaml document.
```yaml id="9t5s9d"
Gebruiker: admin
Wachtwoord: pass

```
Nu verschijnt de Mongo Express webinterface waarmee je MongoDB kan beheren.

<img width="1000" height="600" alt="image" src="https://github.com/user-attachments/assets/2074687c-07f8-4067-a833-1d08b5333e78" />


# Docker commando's voor MongoDB beheer

## Containers bekijken

```bash id="4q1z8w"
docker ps
```



## Container stoppen

```bash id="8v6t1k"
docker stop mongodb_container
```



## Container opnieuw starten

```bash id="2m7p4x"
docker start mongodb_container
```



## Logs bekijken

```bash id="1a9n5r"
docker logs mongodb_container
```


## Verbinden met MongoDB container

```bash id="6f0s3l"
docker exec -it mongodb_container mongosh
```


# MongoDB beheren via Mongo Express

Mongo Express is een webinterface voor MongoDB.

Hiermee kan je:

* databases bekijken
* collecties aanmaken
* documenten toevoegen
* queries uitvoeren
* data verwijderen

# Voorbeeld van een database aanmaken

## Stap 1 — Maak een database

Naam:

```text id="5k2n8b"
schoolDB
```
<img width="1000" height="400" alt="image" src="https://github.com/user-attachments/assets/dbe5960f-d0a1-4ecf-b09e-adca103f247f" />


## Stap 2 — Maak een collectie

Naam:

```text id="4n7t1v"
students
```
<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/97060cf2-752b-41bb-a73f-4dface2958d9" />


## Stap 3 — Voeg een document toe

```json id="9p4r6x"
{
  "naam": "Jan Peeters",
  "leeftijd": 21,
  "opleiding": "Toegepaste Informatica"
}
```
<img width="1000" height="750" alt="image" src="https://github.com/user-attachments/assets/d2e02bc0-61ac-4e73-8d39-943422a38ffe" />


# Persistente opslag met Docker Volumes

## Waarom volumes gebruiken?

Zonder volumes gaat alle data verloren wanneer een container verwijderd wordt.

Daarom gebruiken we:

```yaml id="0s7d3f"
volumes:
  - mongodb_data:/data/db
```

Hierdoor blijft de database persistent opgeslagen.

# Basisbeheer van MongoDB

# Back-ups maken

Gebruik volgend commando:

```bash id="2x8n4q"
docker exec mongodb_container mongodump --out /backup
```


# Back-up kopiëren naar lokale computer

```bash id="5w9m1l"
docker cp mongodb_container:/backup ./backup
```


# Back-up terugzetten

```bash id="8r6y2t"
docker exec mongodb_container mongorestore /backup
```


# Schaalbaarheid van MongoDB

MongoDB ondersteunt horizontale schaalbaarheid via:

* replication;
* sharding;
* clustering.

Dit maakt MongoDB geschikt voor grote applicaties en cloudomgevingen.

# Problemen en oplossingen

## Probleem: poort 27017 is al in gebruik

Pas de poort aan in docker-compose.yml:

```yaml id="6z1n5r"
ports:
  - "27018:27017"
```


## Probleem: Mongo Express kan niet verbinden

Controleer:

* gebruikersnaam
* wachtwoord
* container namen
* docker logs

Gebruik:

```bash id="7c3p9m"
docker logs mongo_express
```


# Handige bronnen

## Docker documentatie

* https://docs.docker.com/

## MongoDB documentatie

* https://www.mongodb.com/docs/

## MongoDB Docker image

* https://hub.docker.com/_/mongo

## Mongo Express

* https://hub.docker.com/_/mongo-express


# Conclusie

Met Docker Compose kon ik eenvoudig een volledige MongoDB omgeving opzetten inclusief beheerinterface.

MongoDB biedt:

* flexibiliteit
* schaalbaarheid
* snelle prestaties
* eenvoudige integratie met moderne applicaties

