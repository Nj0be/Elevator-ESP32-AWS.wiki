Come hardware utilizzeremo:
* una scheda ESP32-S3-WROOM-1
* 4 bottoni
* 4 led
* cavi e resistenze varie

![20250530_114503](https://github.com/user-attachments/assets/4963804a-2ebc-4c8a-898e-dbf1e5c1e115)

Siamo andati a collegare i 4 bottoni con 4 pin di input dell'ESP32, utilizzando le resistenze interne di pulldown.\
Per i led invece li abbiamo semplicemente collegati a 4 pin di output utilizzando delle resistenze da 220 Ohm per evitare di bruciarli.

I led indicheranno il piano corrente se attivati con luminosità massima e il piano selezionato se attivati con luminosità ridotta (tramite PWM).\
I bottoni servono per selezionare il piano in cui spostarsi, utilizzabili solo se l'ascensore è fermo.