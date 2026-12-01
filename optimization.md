---
layout: default
---

# Bike to the future: How can Chicago improve its Public bike share system to better serve its citizens? 

## Divvy's evolution over the years

Our analysis must start with a dive into Divvy's usage and into its user's habits! Let's start by looking at how the network is used throughout different time periods:

### Some numbers
Chiffres sur le réseau, nombre de trips depuis 2021 0u 2022 et nombre de stations en 2026

Our analysis reveals that Divvy's usage has increased drastically after covid [Fig.1], following this, the data collected after 2022 will be used for all computations as it represents current habits of the users of the network.

![Cycling infrastructure in Chicago]({{ '/assets/img/years_usage.png' | relative_url }})

*Figure 1. Evolution of bike trips over time.*


  

### Size of the network
Map: map des stations par nombre de docks 

![Cycling infrastructure in Chicago]({{ '/assets/img/docks_per_station.png' | relative_url }})

*Figure 2. Size of Divvy stations*

### Divvy usage
Map: map des nombre de trips moyens par jour et par station


![Cycling infrastructure in Chicago]({{ '/assets/img/arr_and_dep.png' | relative_url }})

*Figure 3. Bike flow through Divvy stations*







## Optimization of the biking system



état du réseau

1) comment on définit over and underutilisation d'une station et remplissage

2) over and underutilisation: regarder les nombres de départ et arrivées (sans forcément faire gaffe au nombre de docks)
On étudie ça sur l'année/ le mois/ la semaine

3) on ajoute la dimension du nombre de docks, cette fois on regarde comment le remplissage évolue sur le temps d'UNE JOURNEE

4) parallele avec les stations de L train 

5) correlation des stations de L train avec l'utilisation des stations Diivy - à quel point on a les données de transport publics dans la journée? prace que si on a pas, autant regarder uniquemnet l'utlization et non le remplissage 

6) Classification des stations
- over utilized - far from L train
- over utilized - close to L train
- under utilized - far from L train
- under utilized - close to L train

7) au niveau remplissage: si on aggrandit les stations over utilized (proche des transport) et qu'on retrecit les stations underutilized (proche des transports), qu'est ce qu'il se passe

8) mettre des stations vers les overutilized loin des transports, qu'est ce qu'il se passe, est-ce qu'on peut modéliser
