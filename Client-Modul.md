# Tür Client

* [NodeMCU](http://nodemcu.readthedocs.io/en/dev/)
* Lua
* Einfaches TCP basiertes Protokoll
    + Client sagt `'OPEN'` oder `'CLOSED'`, wenn sich der Türstatus ändert
    + wenn kein `'ACK'` zurück kommt, wird wiederholt
