## Hardware Utilizzato

- **Scheda:** ESP32-S3-WROOM-1  
- **Ingressi:** 4 bottoni  
- **Uscite:** 4 LED  
- **Materiale aggiuntivo:** cavi e resistenze varie

![Collegamenti hardware](https://github.com/user-attachments/assets/4963804a-2ebc-4c8a-898e-dbf1e5c1e115)

## Collegamenti e Configurazione

Abbiamo collegato i 4 bottoni a 4 pin di input dell'ESP32, sfruttando le resistenze interne di pull-down per mantenere lo stato basso quando il bottone non è premuto.

I LED sono collegati a 4 pin di output, ciascuno con una resistenza da 220 Ω in serie per proteggerli da eventuali sovracorrenti.

## Funzionamento

- I LED indicano il piano corrente con luminosità massima, mentre il piano selezionato è evidenziato con luminosità ridotta tramite modulazione PWM.
- I bottoni permettono di selezionare il piano di destinazione, ma solo quando l'ascensore è fermo.
