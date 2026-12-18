# FTTH customers by cabinet and splitter

Web application to view and maintain FTTH customer records, organized by cabinet and splitter, with their locations on a map.

Developed by Adel Sidi M'Hamed for the Fiber Optics Department of RIMATEL, Mauritania.

> **Internal tool: the source code is not published.** The screenshots were taken with fictitious data (made-up customers, phone numbers and locations). The interface is in French.

## Overview

![Cabinet dashboard](captures/01-cabinets.png)
*Dashboard: customers and splitters per cabinet, and splitters over capacity.*

![Cabinet page](captures/02-cabinet.png)
*Cabinet page: occupancy of each splitter and map of its customers.*

![Splitter page](captures/03-splitter.png)
*Splitter page: the customer on each port; ports shared by several customers are shown in red.*

![Customer search](captures/04-clients.png)
*Search by reference, name or phone number, with filters and Excel export.*

![Customer record](captures/05-fiche-client.png)
*Customer record: connection details, location, and corrections by an administrator.*

## Features

- **Dashboard by cabinet** and a list of the most loaded splitters.
- **Cabinet and splitter pages**: occupancy gauge, ports P1 to P8, customer map.
- **Search and filters** by cabinet, splitter, service and status, with Excel export of the results.
- **Customers to complete**: those without a usable cabinet or splitter.
- **Import of the subscription export** (Excel): cabinet and splitter names are standardized and coordinates are read in several formats. Outlier locations are flagged.
- **FTTH network map**, with search for a network element or a place.
- **History** of every change: who, when, value before and after.
- **Accounts** with administrator or read-only access.

## Technologies

Python (Flask, Jinja), SQLite, Leaflet for maps, openpyxl for Excel import and export.
