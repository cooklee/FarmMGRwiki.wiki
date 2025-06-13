# Komendy 
* 100 - rozpocznij sesje udojową (IN)  
* 110 - zakończ sesje udojową  
* 200 - krowa weszła na punkt udojowy  
* 210 - krowa wyszła z punktu udojowego  
* 300 - oznacz krowę jako chorą  

|id_comman  | payload                                | pochodzenie | id_odp | Opis                                                      |
|-----------|----------------------------------------|-------------|--------|-----------------------------------------------------------|
| 100       | brak                                   | MilkPoint   | 101    |rozpoczęcie sesji udojowej                                 |
| 101       | <id_sesji>                             | FarmMgr     | ---    |                                                           |
| 110       | <id_sesji>                             | MilkPoint   | 111    |zamknięcie sesji udojowej                                  |
| 111       |                                        | FarmMgr     | ---    |                                                           |
| 200       | <milkpoint_id; cow_id>                 | MilkPoint   | 201    |rozpoczecie dojenia krowy                                  |
| 201       |                                        | FarmMgr     | ---    |                                                           |
| 210       | <milkpoint_id; cow_id, milk>           | MilkPoint   | 211    |zakonczenie dojenia krowy                                  |
| 211       |                                        | FarmMgr     | ---    |                                                           |
| 300       | <cow_id>                               | MilkPoint   | 301    |oznacz krowe jako chorą                                    |
| 301       |                                        | FarmMgr     | ---    |                                                           |
