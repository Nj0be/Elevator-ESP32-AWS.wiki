# Progetto Ascensore IoT con ESP32

## Hardware Utilizzato

Il sistema è basato sui seguenti componenti hardware:

- **Scheda di controllo:** ESP32-S3-WROOM-1  
- **Ingressi utente:** 4 pulsanti (bottoni)  
- **Indicatori di stato:** 4 LED  
- **Componenti aggiuntivi:** cavi e resistenze da 220 Ω per protezione dei LED  

![Diagramma del sistema](https://github.com/user-attachments/assets/4963804a-2ebc-4c8a-898e-dbf1e5c1e115)

## Collegamenti e Configurazione

I componenti hardware sono stati collegati come segue:

1. **Bottoni**  
   - Connessi a 4 pin di input digitali dell'ESP32.  
   - Configurati con resistenze interne di pull-down per mantenere i pin a uno stato logico basso quando i bottoni non sono premuti.  
   
2. **LED**  
   - Collegati a 4 pin di output digitali dell'ESP32.  
   - Protezione garantita da resistenze in serie da 220 Ω per evitare danni ai LED.  
   - Gestiti tramite modulazione PWM per regolare la luminosità in base alla funzione svolta.

## Logica Operativa

- **Indicatori LED**  
  - **Luminosità massima:** Indica il piano corrente in cui si trova l'ascensore.  
  - **Luminosità ridotta:** Mostra il piano selezionato dall'utente come destinazione.  

- **Pulsanti di selezione**  
  - Consentono di scegliere il piano desiderato.  
  - Attivi solo quando l'ascensore è fermo per garantire la sicurezza e la coerenza del sistema.

## Scalabilità e Possibilità di Espansione

Questo sistema è stato progettato con un'architettura modulare e facilmente scalabile, rendendo possibile l'implementazione di ulteriori piani o l'integrazione di nuove funzionalità senza richiedere modifiche significative alla struttura esistente. Ad esempio, potrebbe essere ampliato con sensori di posizione per determinare con maggiore precisione il piano corrente o con ulteriori dispositivi di controllo e monitoraggio.

