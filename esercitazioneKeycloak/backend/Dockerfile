FROM python:3.12-slim
RUN apt-get update  && apt-get install -y git 
WORKDIR /app

RUN git clone -b develop --single-branch https://github.com/mmenapace/SomeBankingApp .  

WORKDIR /app/backend
#tra i requirements manca fastapi, lo aggiungo a parte
RUN pip install --no-cache-dir fastapi
RUN pip install --no-cache-dir -r requirements.txt
#-r con pip install specifica di installare dalla lista di requirements

EXPOSE 8000
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"] 
#equivale a uvicorn main:app --host 0.0.0.0 --port 8000
