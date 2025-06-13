# Komendy 
* 100 - pobierz listę krów (IN)  
* 200 - dodaj krowę do systemu (OUT)  
* 210 - usuń krowę z systemu (OUT)  
* 300 - pobranie nazwy stada (In)  

|id_comman  | payload                                | pochodzenie | id_odp | Opis                                                      |
|-----------|----------------------------------------|-------------|--------|-----------------------------------------------------------|
| 100       | brak                                   | SCS         | 101    |pobranie przez SCS listy krów                              |
| 101       | [<cow_id; cow_name, herd_id>,...]      | FarmMgr     | ---    |                                                           |
| 200       | <cow_id;cow_name;herd_id>              | FarmMgr     | 201    |dodanie przez FarmMgr Krowy do SCS                         |
| 201       | ""                                     | SCS         | ---    |                                                           |
| 210       | <cow_id>                               | FarmMgr     | 211    |usunięcie krowy z farmy                                    |
| 211       | ""                                     | SCS         | ---    |                                                           |
| 300       | <herd_id>                              | SCS         | 301    |pobranie nazwy stada                                       |
| 301       | <herd_id, herd_name, farmMgr>          | FarmMgr     |        |                                                           |