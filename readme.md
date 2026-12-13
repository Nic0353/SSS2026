# Readme del repository del corso Strumenti di sviluppo software

## Esercitazione Docker compose
Per buildare e runnare i docker compose presenti nella directory, utilizzando docker compose bisogna seguire i seguenti passaggi:
Buildare i dockerfile di backend,frontend e proxy(devo trovarmi all'interno della cartella "esercitazioneCompose"):
- ```bash docker build -t backend ./backend```
- ```bash docker build -t frontend ./frontend```
- ```bash docker build -t proxy ./proxy ```
A questo punto le immagini sono state "buildate" e posso essere "runnate" tutte insieme con docker compose usando il comando:
```bash docker compose up```
Per verificare che l'applicazione funzioni bisogna controllare localhost alla porta 8080.

Nota riguardante il file .yaml: il proxy viene riavviato nel caso in cui non trovi backend o frontend perchè ho notato che potevano verificarsi delle race conditions che causavano l'uscita del proxy nel caso in cui il proxy si fosse attivato prima del backend.

## Esercitazione Jenkins
Per verificare il funzionamento di questa esercitazione è necessario installare Jenkins tramite docker, può essere fatto seguendo la [guida](https://www.jenkins.io/doc/book/installing/docker/).
A questo punto si prosegue in ordine:
1. Aprire un browser e cercare (http://localhost:8080)
2. Configurare jenkins 
3. Creare un nuova pipeline in cui devono essere inserite le seguenti impostazioni: 
    1. Definition: pipeline script from SCM
    2. SCM: Git
    3. Repository: URL della repo: "https://github.com/Nic0353/SSS2026.git"
    4. Credentials: none
    5. Branch specifier: */main
    6. Script Path: esercitazioneJenkins/jenkins/jenkinsfile
4. "Buildare" con "Build now" e controllare sulla console che sia andato tutto correttamente.

