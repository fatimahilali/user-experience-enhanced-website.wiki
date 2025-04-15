# Lighthouse test – Transavia.com

Voor dit onderzoek heb ik een Lighthouse test gedaan op [transavia.com](https://www.transavia.com), voor zowel mobiel als desktop. Hieronder de resultaten in tabelvorm.

---

##  Mobiele versie

###  Score
| Score |
|-------|
| **76** – redelijk, maar kan beter |

###  Wat ging niet goed

| Probleem                              | Uitleg                                      |
|---------------------------------------|---------------------------------------------|
| Groot element laadt traag             | Duurt te lang om te laden                   |
| Te veel JavaScript                    | Er wordt onnodige code geladen.             |
| Ongebruikte CSS                       | Er wordt onnodige styling geladen           |
| Code blokkeert laden.                 | JS en CSS vertragen het opstarten           |
| Oude JavaScript                       | Niet aangepast voor moderne browsers        |

###  Wat ging goed

| Positief                              | Uitleg                                      |
|---------------------------------------|---------------------------------------------|
| Alles blijft op z’n plek               | Alles blijft netjes staan                   |
| Weinig blokkering                     | Scripts vertragen bijna niks                |
| Redelijke zichtbaarheidssnelheid      | Content komt redelijk snel in beeld         |

###  Conclusie

| Mobiele conclusie |
|-------------------|
| De site werkt oké op mobiel, maar is nog niet super snel. Vooral het opschonen van overbodige code en sneller tonen van grote elementen kan helpen. |

---

##  Desktopversie

###  Score
| Score |
|-------|
| **99** – bijna perfect  |

###  Wat ging niet goed

| Probleem                              | Uitleg                                      |
|---------------------------------------|---------------------------------------------|
| Ongebruikte JavaScript                | Er wordt code geladen die niet nodig is     |
| Ongebruikte CSS                       | Er zit styling in die niet gebruikt wordt   |
| Verkeerde afbeeldingsformaten         | Afbeeldingen zijn niet in het beste formaat |
| Kleine vertraging                     | Een paar dingen zorgen nog voor wat vertraging|

###  Wat ging goed

| Positief                              | Uitleg                                      |
|---------------------------------------|---------------------------------------------|
| Snelle laadtijd                       | Alles komt snel in beeld                    |            |
| Alles blijft op z’n plek              | Pagina blijft netjes                        |
| Geen blokkering                       | Scripts houden niks tegen                   |
| Snelheid                              | Goede gebruikerservaring                    |

###  Conclusie

| Desktop conclusie |
|-------------------|
| De desktopversie is super goed. Alleen nog kleine verbeteringen nodig zoals betere formaten en minder overbodige code. |