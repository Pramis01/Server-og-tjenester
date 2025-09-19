# Server-og-tjenester

Dokumentasjon – Webserver og “fildeling” med Python HTTP-server

1. Oppsett av mappe til fildeling

Jeg laget en mappe som heter Fildeling:

    mkdir ~/Fildeling


I denne mappen legger jeg alle skjermbilder jeg tar på Ubuntu.

2. Starte webserver på Ubuntu (Raspberry Pi)

Jeg brukte Python sin innebygde HTTP-server:

    cd ~/Fildeling
    sudo python3 -m http.server 8080
    

Dette gjør at alt innholdet i mappen blir tilgjengelig via nettleser på port 8080.

3. Finne IP-adresse til Raspberry Pi

Jeg brukte:

    ip a


IP-adressen :10.200.10.26

<img width="2560" height="1440" alt="3" src="https://github.com/user-attachments/assets/ca8dec24-86c9-42f2-8335-7cab1734cfd2" />


4. Test fra Windows 11-PC

På PC-en åpnet jeg nettleseren og skrev inn:

    http://10.200.10.26:8080

Da fikk jeg opp en liste over filene i Fildeling-mappen.

<img width="1458" height="883" alt="Screenshot 2025-09-19 at 09 31 43" src="https://github.com/user-attachments/assets/f784567e-62ec-491a-bf06-981e8c94faec" />

Når jeg klikket på en fil (f.eks. screenshot.png), åpnet den direkte i nettleseren.

5. Resultat

Jeg kunne nå dele filer/skjermbilder mellom Ubuntu på Raspberry Pi og Windows 11-PC via nettverk, uten å bruke Samba eller annen programvare.

Dette fungerer både som en enkel webserver og en fildelingstjeneste.
