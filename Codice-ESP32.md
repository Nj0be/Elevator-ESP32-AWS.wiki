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

Appena acceso, l'ESP32 si andrà a collegare al WiFi tramite le credenziali salvate nel file "se