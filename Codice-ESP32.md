Le schede della Espressif si possono programmare utilizzando due framework:
* ESP-IDF è un framework professionale per lo sviluppo di applicazioni IOT su dispositivi ESP. Fornisce un supporto nativo a FreeRTOS, una migliore gestione della memoria e la possibilità di utilizzare l'elaborazione multicore
* Arduino invece è un framework pensato più per hobbisti, noto per la sua facilità d'uso e per l'ampia gamma di librerie di terze parti presenti, utili per gestire sensori aggiuntivi o, come nel nostro caso, per l'elaborazione di file JSON e la gestione del protocollo MQTT.

Dato lo scopo didattico del progetto, abbiamo scelto di utilizzare il framework di Arduino.

Successivamente abbiamo scelto l'ambiente di sviluppo, tra cui spiccano due principali scelte:
* Arudino IDE, un software gratuito e open-source che permette di scrivere, compilare e caricare codice per le schede Arduino. È l'ambiente di sviluppo ufficiale per le schede Arduino e si basa su un editor di testo, un compilatore, un caricatore e altre funzionalità utili per la programmazione. 
* Platformio, un plugin open source di VS Code per lo sviluppo embedded. Consente di programmare utilizzando tutti e tre i principali framework, ovvero Arduino, ESP-IDF e MicroPython. In sostanza, è un ambiente di sviluppo integrato alternativo all'IDE di Arduino.

Nonostante la scelta di utilizzare il framework di Arduino, ci siamo affidati a Platformio data la sua semplicità e immediatezza.

Infine l'ultima scelta è stata quella delle librerie. Infatti, come accennavo prima, è stato necessario utilizzare 2 librerie:
* Per serializzare e deserializzare documenti JSON, abbiamo scelto ArduinoJson
* Per la comunicazione tramite protocollo MQTT, abbiamo scelto la libreria "MQTT", in particolare MQTTClient.

Il compito dell'ESP32 è di gestire l'ascensore e inviare il relativo stato in cloud.

Inizialmente andiamo a definire e a creare tutti le cose di cui abbiamo bisogno:
```c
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

Per memorizzare tutte le credenziali, sia del WIFI che di AWS, è stato creato un file "secrets.h" che contiene le seguenti variabili:
```c
#define THINGNAME "Nome oggetto"

const char WIFI_SSID[] = "SSID";
const char WIFI_PASSWORD[] = "password";
const char AWS_IOT_ENDPOINT[] = "xxxxx.amazonaws.com";

// Certificate Authority di Amazon
static const char AWS_CERT_CA[] PROGMEM = R"EOF(
-----BEGIN CERTIFICATE-----
-----END CERTIFICATE-----
)EOF";

// Certificato del dispositivo
static const char AWS_CERT_CRT[] PROGMEM = R"KEY(
-----BEGIN CERTIFICATE-----
-----END CERTIFICATE-----
)KEY";

// Chiave privata del dispositivo
static const char AWS_CERT_PRIVATE[] PROGMEM = R"KEY(
-----BEGIN RSA PRIVATE KEY-----
-----END RSA PRIVATE KEY-----
)KEY";
```

Appena acceso, l'ESP32 si andrà a collegare al WiFi e ad AWS, richiedendo l'ultima configurazione:
```c
void publishMessage() {
    JsonDocument doc;
    doc["device_id"] = "esp32";
    doc["current_floor"] = elevator.getCurrentFloor();
    doc["selected_floor"] = elevator.getSelectedFloor();
    char jsonBuffer[512];
    serializeJson(doc, jsonBuffer); // print to client

    client.publish(DATA_PUBLISH_TOPIC, jsonBuffer);
}

void requestInitialConfig() {
    JsonDocument doc;
    doc["topic"] = "elevator/esp32/sub";
    char jsonBuffer[512];
    serializeJson(doc, jsonBuffer); // print to client

    client.publish(BOOT_PUBLISH_TOPIC, jsonBuffer);
}

void messageHandler(String &topic, String &payload) {
    Serial.println("incoming: " + topic + " - " + payload);

    JsonDocument doc;
    deserializeJson(doc, payload);
    unsigned int current_floor = doc["current_floor"];
    unsigned int selected_floor = doc["selected_floor"];
    elevator.start(current_floor, selected_floor);
}

void connectAWS() {
    WiFi.mode(WIFI_STA);
    WiFi.begin(WIFI_SSID, WIFI_PASSWORD);

    Serial.println("Connecting to Wi-Fi");

    while (WiFi.status() != WL_CONNECTED) {
        delay(500);
        Serial.print(".");
    }

    // Configure WiFiClientSecure to use the AWS IoT device credentials
    net.setCACert(AWS_CERT_CA);
    net.setCertificate(AWS_CERT_CRT);
    net.setPrivateKey(AWS_CERT_PRIVATE);

    // Connect to the MQTT broker on the AWS endpoint we defined earlier
    client.begin(AWS_IOT_ENDPOINT, 8883, net);

    // Create a message handler
    client.onMessage(messageHandler);

    Serial.print("Connecting to AWS IOT");

    while (!client.connect(THINGNAME)) {
        Serial.print(".");
        delay(100);
    }

    if (!client.connected()) {
        Serial.println("AWS IoT Timeout!");
        return;
    }

    // Subscribe to a topic
    client.subscribe(BOOT_SUBSCRIBE_TOPIC);

    // Request initial config
    requestInitialConfig();

    Serial.println("AWS IoT Connected!");
}
```

Nel setup di arduino configuriamo la seriale, chiamiamo la procedura appena descritta per la connessione ad AWS e configuriamo i vari pin dei bottoni e led:
```c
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

Nel loop invece, aggiorniamo l'ascensore e monitoriamo i bottoni per eventuali pressioni. Successivamente andiamo ad accendere i led in base allo stato attuale dell'ascensore:
```c
void loop() {
    if(elevator.update()) {
        publishMessage();
    }

    //delay(1000);
    //Serial.println(digitalRead(1));
    //digitalWrite(2, digitalRead(1));
    //digitalWrite(5, digitalRead(1));

    if ((digitalRead(BUTTON_1) + digitalRead(BUTTON_2) + digitalRead(BUTTON_3) + digitalRead(BUTTON_4)) == 1){
        if (digitalRead(BUTTON_1)) {
            if (elevator.moveToFloor(0)) publishMessage();
        }
        if (digitalRead(BUTTON_2)) {
            if (elevator.moveToFloor(1)) publishMessage();
        }
        if (digitalRead(BUTTON_3)) {
            if (elevator.moveToFloor(2)) publishMessage();
        }
        if (digitalRead(BUTTON_4)) {
            if (elevator.moveToFloor(3)) publishMessage();
        }
    }

    client.loop();

    analogWrite(LED_1, 0);
    analogWrite(LED_2, 0);
    analogWrite(LED_3, 0);
    analogWrite(LED_4, 0);

    switch (elevator.getSelectedFloor()) {
        case 0:
            analogWrite(LED_1, SELECTED_FLOOR_BRIGHTNESS);
            break;
        case 1:
            analogWrite(LED_2, SELECTED_FLOOR_BRIGHTNESS);
            break;
        case 2:
            analogWrite(LED_3, SELECTED_FLOOR_BRIGHTNESS);
            break;
        case 3:
            analogWrite(LED_4, SELECTED_FLOOR_BRIGHTNESS);
            break;
    }

    switch (elevator.getCurrentFloor()) {
        case 0:
            analogWrite(LED_1, CURRENT_FLOOR_BRIGHTNESS);
            break;
        case 1:
            analogWrite(LED_2, CURRENT_FLOOR_BRIGHTNESS);
            break;
        case 2:
            analogWrite(LED_3, CURRENT_FLOOR_BRIGHTNESS);
            break;
        case 3:
            analogWrite(LED_4, CURRENT_FLOOR_BRIGHTNESS);
            break;
    }

    // delay to prevent early reset of led
    delay(20);
}
```

Infine il tutto verrà gestito tramite la classe Elevator:
```c
#include <Arduino.h>

#define FLOOR_TIME 1500

class Elevator {
private:
    unsigned int floors = 1;
    unsigned int current_floor = UINT32_MAX;
    unsigned int selected_floor = UINT32_MAX;
    unsigned int last_update = 0;

public:
    Elevator(unsigned int floors): floors(floors) {}

    void start(unsigned int new_current_floor, unsigned int new_target_floor) {
        current_floor = new_current_floor;
        selected_floor = new_target_floor;
        last_update = millis();
    }

    bool moveToFloor(unsigned int floor) {
        // if not started
        if (current_floor == UINT32_MAX || selected_floor == UINT32_MAX) return false;

        // if moving
        if (!isIdle()) return false;

        if (floor >= floors) return false;
        if (floor == selected_floor) return false;

        selected_floor = floor;
        last_update = millis();

        return true;
    }

    bool update() {
        // if not started
        if (current_floor == UINT32_MAX || selected_floor == UINT32_MAX) return false;

        if (current_floor == selected_floor || millis() - last_update < FLOOR_TIME) return false;

        if (selected_floor < current_floor) current_floor--;
        else if (selected_floor > current_floor) current_floor++;

        last_update = millis();

        return true;
    }

    unsigned int getFloors() { return floors; }
    unsigned int getCurrentFloor() { return current_floor; }
    unsigned int getSelectedFloor() { return selected_floor; }
    unsigned int isIdle() { return current_floor == selected_floor; }
};
```