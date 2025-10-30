#Stage 1: the build stage
FROM python:3.8-slim as Build

WORKDIR /app

# Install system dependencies needed for mysqlclient
RUN apt-get update && apt-get install -y \
    default-libmysqlclient-dev \
    build-essential \
    pkg-config \
    && rm -rf /var/lib/apt/lists/*
    
COPY . . 

RUN pip install flask mysqlclient


#Stage 2: Production Stage
FROM python:3.8-slim

WORKDIR /app

COPY --from=Build /app /app

EXPOSE 5000

CMD ["python", "app.py"]