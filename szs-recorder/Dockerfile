FROM python:3.12-slim

ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1
ENV PYTHONPATH=/app

WORKDIR /app

COPY payload.b64.* /tmp/szs-payload/

RUN cat /tmp/szs-payload/payload.b64.* | base64 -d | tar -xz -C /app \
  && rm -rf /tmp/szs-payload

RUN python -m pip install --no-cache-dir --upgrade pip \
  && python -m pip install --no-cache-dir -r requirements.txt

EXPOSE 8787

CMD ["sh", "-c", "python -m uvicorn granola_clone.app:app --host 0.0.0.0 --port ${PORT:-8787}"]
