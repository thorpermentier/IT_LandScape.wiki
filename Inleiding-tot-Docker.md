# Wat is Docker?
Docker is een open-source platform dat ontwikkelaars toelaat om applicaties te verpakken, distribueren en uitvoeren in zogenaamde containers. Een container bevat alles wat een applicatie nodig heeft om te draaien: code, runtime, bibliotheken en configuraties. Hierdoor werkt de applicatie consistent, ongeacht de omgeving (lokaal, test, productie).

Docker maakt gebruik van OS-level virtualisatie, waardoor containers lichtgewicht en efficiënt zijn.

# Waarom gebruiken we Docker?
Docker wordt gebruikt om softwareontwikkeling en deployment te vereenvoudigen en te versnellen. Het elimineert het klassieke probleem: “werkt op mijn machine”.

Belangrijke redenen:
* Uniforme runtime-omgeving
* Snellere deployments
* Betere samenwerking tussen teams (DevOps)
* Schaalbaarheid en flexibiliteit

# Containers vs Virtual Machines

## Virtual Machines (VM’s):
* Volledige besturingssystemen per instance
* Zwaarder (meer geheugen en CPU)
* Langzamere opstarttijd

## Containers:
* Delen de kernel van het host-OS
* Lichtgewicht en snel
* Starten in seconden (of minder)

# Voordelen van Docker

## Portability (overdraagbaarheid):
Containers draaien identiek op elke omgeving waar Docker beschikbaar is.

## Consistency (consistentie):
Geen verschillen meer tussen development, staging en productie.

## Snelheid:
Containers starten snel en gebruiken minder resources dan VM’s.

# Historische context

Docker werd geïntroduceerd in 2013 door Docker Inc.. Het bouwde voort op bestaande Linux-technologieën zoals namespaces en cgroups.

Sindsdien is Docker uitgegroeid tot een kerntechnologie binnen DevOps en cloud-native development. Samen met tools zoals Kubernetes vormt het de basis van moderne infrastructuren.

# Huidige toepassingen

## Webapplicaties:
Eenvoudig deployen van front-end en back-end services.

## Microservices-architectuur:
Elke service draait in een aparte container → schaalbaar en onderhoudbaar.

## CI/CD pipelines:
Docker wordt gebruikt in build- en testprocessen voor consistente omgevingen, bijvoorbeeld in tools zoals Jenkins of GitHub Actions.




