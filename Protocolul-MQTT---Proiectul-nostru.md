Server: Un program sau dispozitiv care actioneaza ca un intermediar intre clienti care publica mesaje si clienti care s-au abonat la diverse subiecte.

Fuctii: 
 -Accepta conectiuni de la clienti.
 -Accepta **mesaje de aplicare** publicate de clienti.
 -Proceseaza cereri diverse precum cea de subcribe sau unsubscribe.
 -Redistribuie mesajele in fuctii de abonarile diferitilor clienti conectati.

Abonare: 
 O abonare comprima un **filtru de topic** (topic filter) si un nivel de QoS maxim. **O abonare este asociata cu o singura sesiune. O sesiune poate contine mai multe abonari. Fiecare abonare dintr-o sesiune are un filtru de topic diferit.**

Numele de topic:
 Etichata atasata unui **mesaj de aplicare** este comparata cu abonarile cunoscute serverului. Serverul trimite o copie mesajului de aplicare fiecarui client care are acel tip de abonament.

FIltrul de topic
O expresie continuta intr-o cerere de abonare, care indica interesul intr-un anumit topic. Exista si conceptul de caracter wildcard.

Sesiune:
O interactiune cu stari intre un client si un server. Sesiunile pot fi doar pe durata conectiuni de retea sau sa fie prelungite pe mai multe conectiuni consecutive.

MQTT Control Pachet: 
Un pachet din protocolul MQTT. Protocolul defineste 14 tipuri de pachete.

UTF-8 encoded strings:
[it's harder than you would expect](https://en.wikipedia.org/wiki/UTF-8)
Protocolul necesita formatarea corecta conform standardului UTF-8. ** In particular this data MUST NOT include 
encodings of code points between U+D800 and U+DFFF .A UTF-8 encoded string MUST NOT include an encoding of the null character U+0000. If a Server or Client receives a Control Packet containing ill-formed UTF-8 it MUST close the Network Connection.**...

