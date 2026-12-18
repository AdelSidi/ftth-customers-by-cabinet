# Clients FTTH par cabinet et splitter

Application web pour consulter et tenir à jour les clients FTTH, classés par cabinet et par splitter, avec leurs positions sur une carte.

Développée par Adel Sidi M'Hamed pour le Département Fibre Optique de RIMATEL, en Mauritanie.

> **Outil interne : le code source n'est pas publié.** Les captures ont été faites avec des données fictives (clients, numéros et positions inventés).

## Aperçu

![Tableau de bord des cabinets](captures/01-cabinets.png)
*Tableau de bord : clients et splitters par cabinet, splitters au-delà de leur capacité.*

![Page d'un cabinet](captures/02-cabinet.png)
*Page d'un cabinet : occupation de chaque splitter et carte des clients.*

![Page d'un splitter](captures/03-splitter.png)
*Page d'un splitter : client de chaque port, ports partagés par plusieurs clients en rouge.*

![Recherche de clients](captures/04-clients.png)
*Recherche par référence, nom ou téléphone, filtres et export Excel.*

![Fiche client](captures/05-fiche-client.png)
*Fiche client : raccordement, position et correction par un administrateur.*

## Fonctionnalités

- **Tableau de bord par cabinet** et liste des splitters les plus chargés.
- **Pages cabinet et splitter** : jauge d'occupation, ports P1 à P8, carte des clients.
- **Recherche et filtres** par cabinet, splitter, service et statut, export Excel du résultat.
- **Clients à compléter** : ceux qui n'ont pas de cabinet ou de splitter exploitable.
- **Import de l'export des abonnements** (Excel) : les noms de cabinets et de splitters sont unifiés et les coordonnées sont lues dans plusieurs formats. Les positions aberrantes sont signalées.
- **Carte du réseau FTTH**, avec recherche d'un élément ou d'un lieu.
- **Historique** de chaque modification : qui, quand, valeur avant et après.
- **Comptes** administrateur ou lecture seule.

## Technologies

Python (Flask, Jinja), SQLite, Leaflet pour les cartes, openpyxl pour l'import et l'export Excel.
