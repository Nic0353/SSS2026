# Readme del repository del corso Strumenti di sviluppo software

## esercitazione Docker compose
Per buildare e runnare i docker compose presenti nella directory, utilizzando docker compose bisogna seguire i seguenti passaggi:
Buildare i dockerfile di backend,frontend e proxy(devo trovarmi all'interno della cartella "esercitazioneCompose"):
- ```bash docker build -t backend ./backend```
- ```bash docker build -t frontend ./frontend```
- ```bash docker build -t roxy ./proxy ```
A questo punto le immagini sono state "buildate" e posso essere "runnate" tutte insieme grazie a docker compose con il comando:
```bash docker compose up```

Nota riguardante il file .yaml: il proxy viene riavviato nel caso in cui non trovi backend o frontend perchè ho notato che potevano verificarsi delle race conditions che causavano l'uscita del proxy nel caso in cui il proxy si fosse attivato prima del backend.

##

