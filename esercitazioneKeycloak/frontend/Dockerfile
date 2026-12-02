# faccio una build muslti-stage per questo uso node AS build
FROM node AS build 

RUN apt-get update && apt-get install -y git
WORKDIR /app 

#copio l'intera applicazione nella cartella app/
RUN git clone -b develop --single-branch https://github.com/mmenapace/SomeBankingApp .  

#dato che questo dockerfile è per il container che gestisce il frontend mi sposto nella cartella frontend
WORKDIR /app/frontend
RUN grep -rl "127.0.0.1:8000" src/ | xargs -r sed -i 's|http://127.0.0.1:8000|/api|g'
RUN npm ci && npm run build

FROM nginx:alpine
#dato che faccio una build multi-stage, vado a prendere dallo stage build il compilato e lo porto nella cartella di default di nginx che serve i file html
COPY --from=build /app/frontend/dist/SomeBankingFrontend/browser /usr/share/nginx/html
