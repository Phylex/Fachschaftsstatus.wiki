# Server Module
## Generelle Funktion
Das Servermodul hoert auf einen (noch festzulegenden port). Es erwartet auf diesem Port entweder den String "offen" oder "geschlossen". Jeder andere String wird ignoriert. 
Falls einer der beiden erlaubten Strings empfangen wurde, wird ein Json File mit dem entsprechenden Status generiert, das dann vom Webserver ueber die Fachschaftswebsite zur verfuegung gestellt wird.