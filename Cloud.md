### Regole di instradamento messaggi
Si è utilizzato AWS IoT Core per creare due regole per l’instradamento dei messaggi:  
- **GetLastElevatorState**  
  - **Query SQL:**  
    ```sql
    SELECT * FROM "elevator/boot/+/pub"
    ```  
  - **Azione della regola:**  
    Invoca la Lambda **SendLastElevatorState**

- **SendElevatorState**  
  - **Query SQL:**  
    ```sql
    SELECT * FROM "elevator/+/pub"
    ```  
  - **Azione della regola:**  
    Invoca la Lambda **SaveElevatorState**

### DynamoDB  
La tabella **ElevatorState** ha la seguente struttura:  
- **Partition key**: `device_id` (String)  
- **Sort key**: `timestamp` (String)  

Viene usata per memorizzare lo stato degli ascensori in ordine cronologico, permettendo query per device e recupero dell’ultima lettura.

---

### SaveElevatorState Lambda  
#### Regola di instradamento messaggi a cui risponde  
GetLastElevatorState  

#### Ruolo e Policy di autorizzazione  
- **AmazonDynamoDBFullAccess**  
  Serve per consentire alla funzione Lambda di eseguire operazioni di scrittura (`PutItem`) sulla tabella DynamoDB **ElevatorState**.

#### Descrizione della funzionalità
Questa funzione riceve dal payload i campi obbligatori `device_id`, `current_floor` e `selected_floor`. Li valida tutti, crea un item aggiungendo un campo `timestamp` con l’ora UTC corrente, e lo salva nella tabella DynamoDB **ElevatorState**. Se uno dei campi manca, solleva un’eccezione. Restituisce un messaggio di conferma in JSON.

### SendLastElevatorState Lambda
#### Regola di instradamento messaggi a cui risponde 
SaveElevatorState 

#### Ruolo e Policy di autorizzazione  
- **AmazonDynamoDBFullAccess**  
  Permette alla funzione di eseguire query (`Query`) sulla tabella DynamoDB **ElevatorState** per recuperare lo stato più recente di un dato `device_id`.
- **AWSIoTFullAccess**  
  Necessaria per pubblicare messaggi sul topic MQTT dell’IoT Core (`iot.publish`) verso il dispositivo.

#### Descrizione della funzionalità
Questa funzione estrae dal campo `topic` del messaggio MQTT il `device_id`, poi esegue una query sulla tabella DynamoDB per ottenere l’ultima voce (ordinata per `timestamp` decrescente). Se non trova alcun record, restituisce un 404. Altrimenti, serializza l’item gestendo i tipi Decimal (convertendoli in interi o float) e pubblica il payload JSON sul topic `elevator/{device_id}/sub` con QoS 1, permettendo al dispositivo di ricevere subito il suo ultimo stato.