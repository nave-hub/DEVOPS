# Service A Dockerfile
FROM python:3.11-slim

WORKDIR /app

RUN addgroup --system appgroup && adduser --system --group appgroup

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .
RUN chown -R appgroup:appgroup /app

EXPOSE 5000

USER appgroup

CMD ["gunicorn", "--bind", "0.0.0.0:5000", "app:app"]
