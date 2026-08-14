FROM python:3.11-slim

WORKDIR /app

COPY vote/requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY vote/ .

EXPOSE 80

CMD ["python", "app.py"]