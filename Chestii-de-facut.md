1.The Server MUST 
369 process a second CONNECT Packet sent from a Client as a protocol violation and disconnect the Client


If the protocol name is incorrect the Server MAY disconnect the Client, or it MAY continue processing the 
391 CONNECT packet in accordance with some other specification. In the latter case, the Server MUST NOT 
392 continue to process the CONNECT packet in line with this specification 

The Server MUST respond to the 
401 CONNECT Packet with a CONNACK return code 0x01 (unacceptable protocol level) and then disconnect 
402 the Client if the Protocol Level is not supported by the Server