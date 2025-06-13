# Kluczowe elementy architektury:
* RabbitMQ:
  * Wymiana komunikatów pomiędzy urządzeniami i centralnym systemem.
  * Routing key organizuje wiadomości według tematyki, FarmMgr, Farm
  * Kolejki zapewniają niezawodne przetwarzanie danych nawet przy czasowych awariach urządzeń.
* Baza Danych postgres z ORM Django pozwala na zapisywanie konfiguracji farmy jak i monitorowanie stanu zwierząt i ich efektywnośći
* Aplikacja Webowa która służy do zarządzania farmą i jej konfiguracją 