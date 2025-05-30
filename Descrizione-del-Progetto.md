Il progetto ruota attorno a un’architettura **cloud serverless** progettata per ricevere e gestire le comunicazioni da una scheda **ESP32** che simula il funzionamento di un ascensore. Il cuore di questa architettura è rappresentato dall’integrazione intelligente di diversi servizi AWS.

## Connessione iniziale: AWS IoT Core

Tutto inizia quando l’ESP32 stabilisce una connessione sicura con **AWS IoT Core**, utilizzando il protocollo **MQTT** su TLS. Questo servizio rappresenta il **gateway** tra il mondo fisico (la scheda) e quello cloud, gestendo l'autenticazione del dispositivo tramite certificati X.509 e consentendogli di pubblicare e ricevere messaggi su specifici topic MQTT.

Una volta che l’ESP32 invia un messaggio, ad esempio per notificare il piano selezionato o il suo piano attuale, questo arriva a **IoT Core** e viene subito valutato da una **regola definita all’interno del servizio stesso**.

## Le regole IoT
Le IoT Rules di AWS IoT Core sono fondamentali per dare "intelligenza" alla pipeline. Una regola, configurata per reagire a un certo topic (es. elevator/esp32/pub), analizza il messaggio MQTT e decide cosa farne.
Nel nostro progetto, per gestire i messaggi in ingresso e in uscita, sono definite due regole MQTT all'interno di AWS IoT Core configurate per attivare una funzione Lambda ciascuna, le quali sono responsabili della logica applicativa:

- **SendElevatorState**: attiva la funzione Lambda SaveElevatorState.
- **GetLastElevatorState**: attiva la funzione Lambda SendLastElevatorState.

Queste regole permettono di separare in modo chiaro le responsabilità tra invio dello stato (dal dispositivo al cloud) e recupero dello stato (dal cloud verso il dispositivo), rendendo il sistema modulare e manutenibile.

## Logica applicativa serverless
Una volta che la funzione Lambda viene invocata, riceve il messaggio dell’ESP32 nel suo corpo ed eseguono le seguenti logiche:

- **SaveElevatorState Lambda**: progettata per ricevere le informazioni relative allo stato attuale dell’ascensore, come il piano corrente e quello selezionato, inviate dal dispositivo. Queste informazioni vengono validate per garantirne la completezza e coerenza, quindi persistite in una tabella DynamoDB dedicata. In questo modo si assicura che ogni variazione di stato venga registrata in modo centralizzato, creando una cronologia consultabile e strutturata dei movimenti dell’ascensore.
- **SendLastElevatorState Lambda**: ha invece il compito di fornire all’ESP32 l’ultimo stato disponibile registrato nel sistema. A partire dal device ID, estratto dal messaggio MQTT in ingresso, viene eseguita una query sulla stessa tabella DynamoDB per ottenere l’ultima voce memorizzata, ordinata in base al timestamp. Se i dati sono presenti, vengono serializzati in un formato compatibile e inviati nuovamente al dispositivo tramite un topic MQTT specifico.

## Ciclo Completo della Comunicazione

L'intero flusso di comunicazione tra l'ESP32 e l'infrastruttura AWS si articola nei seguenti passaggi:

1. **Richiesta dello stato precedente**

   In fase di avvio, l'ESP32 richiedere il proprio ultimo stato.  
   Per farlo, pubblica un messaggio su un topic specifico, includendo nel payload il proprio `device_id`.

2. **Recupero dello stato più recente**

   Questo messaggio viene intercettato dalla regola MQTT `GetLastElevatorState`, che attiva la funzione Lambda `SendLastElevatorState`che recupera l’ultimo stato e lo invia al topic MQTT di ritorno.

3. **Pubblicazione dello stato dell'ascensore**

   Ad ogni spostamento di piano l’ESP32 pubblica il proprio stato (device_id, current_floor, selected_floor) su un topic MQTT.

4. **Elaborazione e salvataggio del dato**

   Il messaggio pubblicato viene intercettato dalla regola MQTT `SendElevatorState`, che attiva la funzione Lambda `SaveElevatorState`.  
   che salva i dati su DynamoDB.

5. **Invio della risposta al dispositivo**

   L’ESP32 riceve immediatamente l’informazione necessaria e può aggiornare correttamente la propria macchina a stati.
