# **Codice ESP32 per la gestione di un ascensore su cloud**

## **Scelta del Framework**

Le schede della Espressif possono essere programmate utilizzando due framework principali, ciascuno con caratteristiche distintive:

- **ESP-IDF**: Framework ufficiale di Espressif per lo sviluppo di applicazioni IoT. È progettato per sviluppatori professionisti e offre:
  - Integrazione nativa con FreeRTOS per il multitasking.
  - Gestione avanzata della memoria per applicazioni complesse.
  - Supporto per l'elaborazione multicore, ideale per sfruttare appieno la potenza dell'ESP32.

- **Arduino Framework**: Un ambiente di sviluppo orientato agli hobbisti, ma ampiamente utilizzato anche per prototipazione rapida e applicazioni didattiche. È noto per:
  - Un'architettura semplice e intuitiva.
  - Una vasta gamma di librerie di terze parti che facilitano l'implementazione di funzioni avanzate come la gestione di sensori, il parsing di file JSON e la comunicazione tramite MQTT.

Per il progetto, abbiamo selezionato il framework **Arduino** per garantire una curva di apprendimento più rapida e un ambiente di sviluppo facilmente accessibile per scopi didattici.

---

## **Scelta dell'Ambiente di Sviluppo**

Per lo sviluppo, abbiamo valutato due ambienti principali:

- **Arduino IDE**:
  - Software gratuito e open-source, ufficialmente supportato dalla comunità Arduino.
  - Comprende un editor di testo semplice, un compilatore integrato e strumenti per il caricamento del firmware.
  - Ideale per progetti di base grazie alla sua immediatezza.

- **PlatformIO**:
  - Un plugin open-source per Visual Studio Code che supporta una vasta gamma di framework, inclusi Arduino, ESP-IDF e MicroPython.
  - Offre funzionalità avanzate come la gestione delle dipendenze, strumenti di debugging e un editor di codice robusto.
  - Rappresenta un'opzione più completa e professionale rispetto ad Arduino IDE.

La scelta è ricaduta su **PlatformIO** per la sua versatilità e per l'esperienza di sviluppo più integrata, particolarmente utile nei progetti IoT.

---

## **Librerie Utilizzate**

Per implementare le funzionalità richieste dal progetto, abbiamo fatto uso delle seguenti librerie:

1. **ArduinoJson**:
   - Una libreria altamente performante per la manipolazione di file JSON.
   - Essenziale per serializzare e deserializzare i dati inviati e ricevuti tramite il protocollo MQTT.
   - Offre un'ottima gestione della memoria, cruciale nei sistemi embedded come l'ESP32.

2. **MQTTClient**:
   - Una libreria leggera e affidabile per implementare il protocollo MQTT, ampiamente utilizzato nelle applicazioni IoT.
   - Facilita la comunicazione tra l'ESP32 e il cloud, garantendo un flusso dati bidirezionale sicuro ed efficiente.

La combinazione di queste librerie consente di integrare una comunicazione robusta e flessibile con la gestione dei dati in formato JSON, rendendo il sistema scalabile e facilmente integrabile in ecosistemi IoT complessi.

---

## **Descrizione del Codice**

L'**ESP32** gestisce un ascensore e invia il relativo stato al cloud tramite AWS IoT.

### **Definizione delle Risorse**

Nel file principale andiamo a definire la luminosità dei led, instanziamo i client WiFi, client MQTT e Elevator ed infine andiamo a definire i pin per bottoni e led:
```cpp
#define CURRENT_FLOOR_BRIGHTNESS 255
#define SELECTED_FLOOR_BRIGHTNESS 40

WiFiClientSecure net = WiFiClientSecure();
MQTTClient client(512);

Elevator elevator(4);

#define BUTTON_1 8
#define BUTTON_2 7
#define BUTTON_3 6
#define BUTTON_4 5

#define LED_1 12
#define LED_2 11
#define LED_3 10
#define LED_4 9
```

Le credenziali Wi-Fi e AWS sono memorizzate in un file separato "secrets.h":
```cpp
#define THINGNAME "NomeOggetto"

const char WIFI_SSID[] = "SSID";
const char WIFI_PASSWORD[] = "password";
const char AWS_IOT_ENDPOINT[] = "xxxxx.amazonaws.com";

// Certificati AWS
static const char AWS_CERT_CA[] PROGMEM = R"EOF(
-----BEGIN CERTIFICATE-----
-----END CERTIFICATE-----
)EOF";

static const char AWS_CERT_CRT[] PROGMEM = R"KEY(
-----BEGIN CERTIFICATE-----
-----END CERTIFICATE-----
)KEY";

static const char AWS_CERT_PRIVATE[] PROGMEM = R"KEY(
-----BEGIN RSA PRIVATE KEY-----
-----END RSA PRIVATE KEY-----
)KEY";
```

### Connessione a Wi-Fi e AWS IoT

Appena avviato, l'ESP32 si connette al Wi-Fi e ad AWS IoT:
```cpp
void connectAWS() {
    WiFi.mode(WIFI_STA);
    WiFi.begin(WIFI_SSID, WIFI_PASSWORD);

    while (WiFi.status() != WL_CONNECTED) {
        delay(500);
        Serial.print(".");
    }

    net.setCACert(AWS_CERT_CA);
    net.setCertificate(AWS_CERT_CRT);
    net.setPrivateKey(AWS_CERT_PRIVATE);

    client.begin(AWS_IOT_ENDPOINT, 8883, net);
    client.onMessage(messageHandler);

    while (!client.connect(THINGNAME)) {
        delay(100);
    }

    client.subscribe(BOOT_SUBSCRIBE_TOPIC);
    requestInitialConfig();
}
```

### Gestione dello stato

Pubblicazione dello stato attuale:
```cpp
void publishMessage() {
    JsonDocument doc;
    doc["device_id"] = "esp32";
    doc["current_floor"] = elevator.getCurrentFloor();
    doc["selected_floor"] = elevator.getSelectedFloor();

    char jsonBuffer[512];
    serializeJson(doc, jsonBuffer);
    client.publish(DATA_PUBLISH_TOPIC, jsonBuffer);
}
```

Richiesta di configurazione iniziale:
```cpp
void requestInitialConfig() {
    JsonDocument doc;
    doc["topic"] = "elevator/esp32/sub";

    char jsonBuffer[512];
    serializeJson(doc, jsonBuffer);
    client.publish(BOOT_PUBLISH_TOPIC, jsonBuffer);
}
```

Ricezione della configurazione iniziale e avvio dell'elevator:
```cpp
void messageHandler(String &topic, String &payload) {
    Serial.println("incoming: " + topic + " - " + payload);

    JsonDocument doc;
    deserializeJson(doc, payload);
    unsigned int current_floor = doc["current_floor"];
    unsigned int selected_floor = doc["selected_floor"];
    elevator.start(current_floor, selected_floor);
}
```

## Setup e Ciclo Principale
### Setup

Nel setup configuriamo i pin e avviamo la connessione:
```cpp
void setup() {
    Serial.begin(9600);
    connectAWS();

    pinMode(BUTTON_1, INPUT_PULLDOWN);
    pinMode(BUTTON_2, INPUT_PULLDOWN);
    pinMode(BUTTON_3, INPUT_PULLDOWN);
    pinMode(BUTTON_4, INPUT_PULLDOWN);

    pinMode(LED_1, OUTPUT);
    pinMode(LED_2, OUTPUT);
    pinMode(LED_3, OUTPUT);
    pinMode(LED_4, OUTPUT);
}
```

### Loop

Nel ciclo principale aggiorniamo l'ascensore e gestiamo i LED in base allo stato:
```cpp
void loop() {
    if (elevator.update()) {
        publishMessage();
    }

    if ((digitalRead(BUTTON_1) + digitalRead(BUTTON_2) + digitalRead(BUTTON_3) + digitalRead(BUTTON_4)) == 1) {
        if (digitalRead(BUTTON_1) && elevator.moveToFloor(0)) publishMessage();
        if (digitalRead(BUTTON_2) && elevator.moveToFloor(1)) publishMessage();
        if (digitalRead(BUTTON_3) && elevator.moveToFloor(2)) publishMessage();
        if (digitalRead(BUTTON_4) && elevator.moveToFloor(3)) publishMessage();
    }

    client.loop();

    analogWrite(LED_1, 0);
    analogWrite(LED_2, 0);
    analogWrite(LED_3, 0);
    analogWrite(LED_4, 0);

    switch (elevator.getSelectedFloor()) {
        case 0: analogWrite(LED_1, SELECTED_FLOOR_BRIGHTNESS); break;
        case 1: analogWrite(LED_2, SELECTED_FLOOR_BRIGHTNESS); break;
        case 2: analogWrite(LED_3, SELECTED_FLOOR_BRIGHTNESS); break;
        case 3: analogWrite(LED_4, SELECTED_FLOOR_BRIGHTNESS); break;
    }

    switch (elevator.getCurrentFloor()) {
        case 0: analogWrite(LED_1, CURRENT_FLOOR_BRIGHTNESS); break;
        case 1: analogWrite(LED_2, CURRENT_FLOOR_BRIGHTNESS); break;
        case 2: analogWrite(LED_3, CURRENT_FLOOR_BRIGHTNESS); break;
        case 3: analogWrite(LED_4, CURRENT_FLOOR_BRIGHTNESS); break;
    }

    delay(20);
}
```

### Classe Elevator

La classe Elevator gestisce il movimento e lo stato dell'ascensore:
```cpp
class Elevator {
private:
    unsigned int floors;
    unsigned int current_floor;
    unsigned int selected_floor;
    unsigned int last_update;

public:
    Elevator(unsigned int floors): floors(floors), current_floor(UINT32_MAX), selected_floor(UINT32_MAX), last_update(0) {}

    void start(unsigned int new_current_floor, unsigned int new_target_floor) { ... }
    bool moveToFloor(unsigned int floor) { ... }
    bool update() { ... }
    unsigned int getFloors() { return floors; }
    unsigned int getCurrentFloor() { return current_floor; }
    unsigned int getSelectedFloor() { return selected_floor; }
    bool isIdle() { return current_floor == selected_floor; }
};
```