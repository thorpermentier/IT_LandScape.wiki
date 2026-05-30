
<img width="266" height="190" alt="image" src="https://github.com/user-attachments/assets/897d1e4f-2152-4fa8-a07b-8e651b26181b" />

## Inleiding

Voor deze opdracht heb ik gekozen voor **WordPress** als Content Management Systeem (CMS).

WordPress is één van de populairste CMS-systemen ter wereld en wordt gebruikt voor blogs, portfolio’s, bedrijfswebsites en webshops. Ik heb voor WordPress gekozen omdat:

* het gebruiksvriendelijk is
* er veel documentatie beschikbaar is
* het eenvoudig werkt met Docker


# Wat is WordPress?

WordPress is een open-source CMS geschreven in **PHP** en maakt gebruik van een **MySQL/MariaDB databank**.

Met WordPress kan je eenvoudig:

* pagina’s maken
* blogposts schrijven
* thema’s installeren
* websites beheren zonder veel code te schrijven

## Belangrijke concepten van WordPress

### Dashboard

Het dashboard is het beheerpaneel van WordPress waar je pagina’s, thema’s en plugins kan beheren.

### Themes

Themes bepalen het uiterlijk van de website.

Voor deze opdracht heb ik een custom thema gebruikt om mijn CV een professionelere uitstraling te geven.

### Plugins

Plugins voegen extra functionaliteiten toe aan WordPress.

Voorbeelden:

* contactformulieren
* SEO-tools
* portfolio modules
* page builders

### Pagina’s en berichten

* **Pagina’s** worden gebruikt voor statische inhoud zoals een CV of contactpagina.
* **Berichten** worden gebruikt voor blogs.

### Gutenberg Editor

WordPress gebruikt standaard de Gutenberg block editor waarmee je inhoud kan opbouwen via blokken.



# Bekende websites die WordPress gebruiken

Enkele bekende websites die WordPress gebruiken:

* TechCrunch
* Sony Music
* BBC America
* Microsoft News Blog



# WordPress opstarten met Docker

## Vereisten

Voor deze opdracht heb je nodig:

* Docker Desktop
* Docker Compose
* Github account


# Stap 1 — Maak een projectmap

Maak eerst een nieuwe map aan.

```bash
mkdir wordpress-docker
cd wordpress-docker
```

# Stap 2 — Maak een docker-compose.yml bestand

Maak een bestand aan met de naam:

```bash
docker-compose.yml
```

Voeg onderstaande code toe:

```yaml
version: '3.9'

services:

  db:
    image: mysql:5.7
    container_name: wordpress_db
    restart: always
    environment:
      MYSQL_DATABASE: wordpress
      MYSQL_USER: wordpressuser
      MYSQL_PASSWORD: wordpresspass
      MYSQL_ROOT_PASSWORD: rootpass
    volumes:
      - db_data:/var/lib/mysql

  wordpress:
    image: wordpress:latest
    container_name: wordpress_site
    depends_on:
      - db
    restart: always
    ports:
      - "8080:80"
    environment:
      WORDPRESS_DB_HOST: db:3306
      WORDPRESS_DB_USER: wordpressuser
      WORDPRESS_DB_PASSWORD: wordpresspass
      WORDPRESS_DB_NAME: wordpress
    volumes:
      - wordpress_data:/var/www/html

volumes:
  db_data:
  wordpress_data:
```


# Stap 3 — Start de containers

Voer volgend commando uit:

```bash
docker compose up -d
```
<img width="1000" height="200" alt="image" src="https://github.com/user-attachments/assets/52092800-a2c8-4512-8d36-b71ed6427b62" />


Docker zal nu:

* een MySQL databank starten;
* een WordPress container starten.


# Stap 4 — Controleer de containers

Gebruik:

```bash
docker ps
```
<img width="1000" height="160" alt="image" src="https://github.com/user-attachments/assets/957b2f59-244a-408f-9ca4-0749e99d4a11" />

Je zou twee actieve containers moeten zien:

* wordpress_site
* wordpress_db


# Stap 5 — Open WordPress

Ga naar:

```text
http://localhost:8080
```
<img width="1000" height="600" alt="image" src="https://github.com/user-attachments/assets/f152e933-e12f-4080-a6f1-3a7932b08cf7" />

Nu verschijnt het installatie-scherm van WordPress.


# Stap 6 — Configureer WordPress

Vul volgende gegevens in:

* Site titel
* Gebruikersnaam
* Wachtwoord
* Emailadres
<img width="1000" height="700" alt="image" src="https://github.com/user-attachments/assets/25b969fb-11b8-45cc-91df-46755aca265c" />

Klik daarna op:

```text
Install WordPress
```


<img width="1000" height="300" alt="image" src="https://github.com/user-attachments/assets/3db15223-ec5e-4f94-b77f-023c50800539" />


<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/005463a6-91b1-4439-915d-a9e55ff0383f" />

# Mijn CV Website

Voor deze opdracht heb ik een online CV gemaakt met WordPress.

## Onderdelen van mijn CV

Mijn website bevat:

* Persoonlijke informatie
* Opleiding
* Vaardigheden
* Werkervaring
* Contactinformatie
* Projecten



# Stappen voor het maken van de CV pagina

## Stap 1 — Thema installeren

Ik heb een custom WordPress thema geïnstalleerd.

Voorbeelden van goede CV thema’s:

* Astra
* Neve
* OceanWP

Ik koos voor een minimalistisch design zodat mijn CV professioneel oogt.
<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/d14b4ac9-9b11-4a76-8cc8-cf14d716b113" />



## Stap 2 — Pagina aanmaken

Via:

```text
Dashboard → Pagina's → Nieuwe pagina
```

heb ik een pagina gemaakt met de naam:

```text
Mijn CV
```

<img width="1000" height="400" alt="image" src="https://github.com/user-attachments/assets/35a592bc-b940-4a1e-982d-1ef33c940f18" />



## Stap 3 — Inhoud toevoegen

Met de Gutenberg editor heb ik verschillende blokken toegevoegd:

* headings
* tekstblokken
* afbeeldingen
* kolommen
* iconen



## Stap 4 — Extra plugins installeren

Ik heb extra plugins gebruikt voor:

* betere layout
* iconen
* contactformulier

Voorbeelden:

* Elementor
* Contact Form 7
<img width="1000" height="600" alt="image" src="https://github.com/user-attachments/assets/fb10e9b3-7c46-4b12-9a4b-d9a453f2b20a" />



# Eindresultaat

De website bevat een moderne online versie van mijn CV met:

* professionele layout
* overzichtelijke structuur
* responsive design
* aangepaste kleuren en lettertypes

Voeg hier een screenshot toe van het eindresultaat.





# Problemen en oplossingen

## Probleem: poort 8080 is al in gebruik

Oplossing:
Pas de poort aan in docker-compose.yml:

```yaml
ports:
  - "8090:80"
```


## Probleem: containers starten niet

Controleer:

```bash
docker logs wordpress_site
```

of:

```bash
docker logs wordpress_db
```


# Handige bronnen

## Docker documentatie

* https://docs.docker.com/

## WordPress Docker image

* https://hub.docker.com/_/wordpress

## WordPress documentatie

* https://wordpress.org/documentation/

## Docker Compose documentatie

* https://docs.docker.com/compose/



# Conclusie

Met Docker kon ik eenvoudig een volledige WordPress omgeving opstarten zonder software lokaal te installeren.

WordPress bleek zeer geschikt voor het maken van een online CV dankzij:

* de gebruiksvriendelijke editor;
* professionele thema’s;
* uitbreidbaarheid via plugins;
* eenvoudige structuur.

Door Docker te gebruiken werd het installatieproces sneller, overzichtelijker en makkelijker reproduceerbaar.
