Welcome to the MQTT-Server-Project wiki!

Acesta este un server de MQTT implementat dupa versiunea 3.1.1

Modelul de functionare cu MQTT

Modelul descris de standardul MQTT functioneaza dupa urmatoarea secventa de actiuni:
- Un client se conecteaza la server ("broker") si isi publica mesajele cu o anumita eticheta ("topic");
- Alti clienti se aboneaza ("subscribe") la broker, la anumite topicuri
- Brokerul transmite mai departe mesajele cu un anumit topic clientilor abonati la acel topic.

## Intrebari:

Ce recomandari aveti pentru arhitectura aplicatiei ?

Ne puteti ajuta sa gasim un client generic, recomandari ?

