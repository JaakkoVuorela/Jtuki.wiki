# Järjestelmätuen ympäristö

Palvelimet on totetutettu virtualisoituna **VMWare**-alustalle. Sen rakenne on seuraava:


![JTverkko](https://user-images.githubusercontent.com/97436995/212892331-da6e890c-bfe4-4c6c-8098-076304780483.png)

## JTAD1

Järjestelmän ensimmäinen hakemistopalvelin on nimeltään _jtad1.sysmaintenance.intra_ ja sillä on kiinteä IP-osoite `192.168.196.10`.

Laiteasetukset ilmenevät seuraavasta taulukosta:

| Asetus | Arvo |
|---|---|
Keskusmuisti | 4 GB
Ytimet | 4
Levytila | 60 GB
Verkkokortti | Host only (VMNet 2)
