Welcome to the MQTT-Server-Project wiki!



Modelul de functionare cu MQTT

Modelul descris de standardul MQTT functioneaza dupa urmatoarea secventa de actiuni:
- Un client se conecteaza la server ("broker") si isi publica mesajele cu o anumita eticheta ("topic");
- Alti clienti se aboneaza ("subscribe") la broker, la anumite topicuri
- Brokerul transmite mai departe mesajele cu un anumit topic clientilor abonati la acel topic.

## Intrebari:

Putem implementa proiectul in ce versiune de MQTT dorim noi ?

Ne puteti ajuta sa gasim un client generic, recomandari ?

