# RABITMQ -  https://www.rabbitmq.com/docs/download 
należy pobrać instalacje zgodną z systemem operacyjnym w przypadku Windowsa korzystamy z tej strony https://www.rabbitmq.com/docs/install-windows#installer instalujemy korzystając z oficjalnego installera i zaznaczamy podczas instalacji że RabitMQ ma być uruchomiony jako serwis
# POSTGRES - https://www.postgresql.org/download/windows/ 
## UWAGA! podczas instalacji postgresa instalator poprosi o hasło należy podać wybrane przez siebie hasło i je zapamiętać będzie potrzebne do konfiguracji systemu
## UWAGA 2! podczas instalacja instalator zapyta się o build stacka - odznaczamy tą opcje 
## UWAGA 3! instalacja prostgresa jest opcjonalna, w przypadku korzystania z wbudowanego silnika sqlite3 nie trzeba nic instalować i konfigurować domyślna konfiguracja jest wystarczająca. na dzień 01.03.2025 nie stwierdza się żadnych błędów wynikających z tej konfiguracji natomiast jest to konfiguracja bez oficjalnego wsparcia wiec musisz się mieć na baczność! 
## REPOZYTORIUM - https://github.com/cooklee/FarmMgr 
Wirtualne Środowisko - tworzymy wirtualne środowisko na bazie python 3.11
Biblioteki - instalujemy wymagane biblioteki z pliku requiremet.txt 
