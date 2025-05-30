## Scopo del progetto

**Elevator-ESP32-AWS** è un progetto che simula il funzionamento di un ascensore "smart", connesso al cloud e in grado di comunicare il proprio stato in tempo reale. L'obiettivo è riprodurre un ciclo completo di interazione tra hardware fisico e servizi serverless, mettendo in evidenza i principi chiave dell’Internet of Things (IoT), come la raccolta dati, l’elaborazione remota e la comunicazione bidirezionale.

Il cuore del sistema è una scheda **ESP32**, che rappresenta il controllore dell’ascensore. Essa riceve input da pulsanti fisici, aggiorna lo stato dell'ascensore e interagisce con AWS per inviare e ricevere dati relativi alla posizione corrente e al piano selezionato.

## State Machine

Il comportamento dell’ascensore è gestito da una **macchina a stati finiti (FSM)** che regola il flusso logico delle operazioni. La FSM parte e termina sempre dallo stato **Idle**, ovvero lo stato in cui l’ascensore è fermo, pronto a ricevere un nuovo comando.

In base al confronto tra il **piano corrente** e il **piano selezionato**, l’ascensore può transitare in due stati:

- **Moving Up**, se il piano selezionato è maggiore di quello attuale.

- **Moving Down**, se il piano selezionato è minore.

Durante la transizione, l’ascensore aggiorna il proprio piano attuale passo dopo passo fino a raggiungere quello selezionato, momento in cui torna allo stato **Idle**.

Questo schema semplice ma efficace permette di modellare il comportamento tipico di un ascensore reale, mantenendo un controllo chiaro sullo stato operativo e facilitando l'integrazione con servizi cloud per il tracciamento e il comando remoto.
<p align="center">
 <img src="https://github.com/user-attachments/assets/e453028f-0c46-4d29-b75f-351ad67d068a" alt="State Machine Diagram"/>
</p>
