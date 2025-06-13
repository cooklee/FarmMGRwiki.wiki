# Założenia
* Struktura wiadomości:
  * Każda wiadomość składa się z trzech elementów, zapisanych w formacie:
     <typ_urządzenia|id_komendy|payload>.
   * typ_urządzenia: określa rodzaj urządzenia,
   * id_komendy: identyfikator komendy,
   * payload: dane związane z konkretną wiadomością, których zawartość zależy od szczegółów komunikatu.
* Komunikacja dwukierunkowa:
   * Każda wysłana wiadomość jest powiązana z odpowiedzią, co zapewnia synchronizację i potwierdzenie odbioru.
* Kanały komunikacyjne:
   * Wiadomości przychodzące są odbierane na kanale FarmMgr,
   * Wiadomości wychodzące są wysyłane na kanale SCS.  

Protokół ten zapewnia uporządkowaną i efektywną wymianę informacji między urządzeniami, z zachowaniem elastyczności w zakresie przesyłanych danych.

# Obsługiwane typy urządzeń 
* 0 - MilkPoint
* 1 - SortApp
* 2 - SCS