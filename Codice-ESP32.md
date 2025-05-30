# Progetto Didattico con ESP32: Gestione di un Ascensore

## **Introduzione**

Le schede della Espressif possono essere programmate utilizzando due framework principali:

- **ESP-IDF**: Un framework professionale per lo sviluppo di applicazioni IoT su dispositivi ESP. Offre:
  - Supporto nativo a FreeRTOS.
  - Migliore gestione della memoria.
  - Elaborazione multicore.

- **Arduino**: Un framework pensato per hobbisti, noto per:
  - Facilità d'uso.
  - Ampia gamma di librerie di terze parti, utili per gestire sensori, file JSON e protocollo MQTT.

Per lo scopo didattico del progetto, abbiamo scelto il framework **Arduino**.

---

## **Scelta dell'Ambiente di Sviluppo**

Due opzioni principali sono state valutate:

- **Arduino IDE**: 
  - Software gratuito e open-source.
  - Ambiente ufficiale per le schede Arduino, con editor di testo, compilatore e caricatore.

- **PlatformIO**: 
  - Plugin open-source per VS Code.
  - Supporta più framework: Arduino, ESP-IDF, MicroPython.
  - Offre un'esperienza più completa rispetto all'Arduino IDE.

Abbiamo scelto **PlatformIO** per la sua semplicità e immediatezza.

---

## **Librerie Utilizzate**

Per soddisfare i requisiti del progetto, abbiamo utilizzato le seguenti librerie:

1. **ArduinoJson**: Per serializzare e deserializzare documenti JSON.
2. **MQTTClient**: Per la gestione della comunicazione tramite protocollo MQTT.

---

## **Descrizione del Progetto**

L'**ESP32** gestisce un ascensore e invia il relativo stato al cloud tramite AWS IoT.

### **Definizione delle Risorse**

Nel file principale definiamo i parametri principali:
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

Le credenziali Wi-Fi e AWS sono memorizzate in un file separato secrets.h:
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