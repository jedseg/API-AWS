# Usamos la misma base ligera que ya dominas
FROM python:3.11-slim

WORKDIR /app

# Instalamos las dependencias
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copiamos la lógica de la API
COPY api.py .

# Exponemos el puerto de Uvicorn
EXPOSE 8000

# Encendemos el orquestador
CMD ["uvicorn", "api:app", "--host", "0.0.0.0", "--port", "8000"]
