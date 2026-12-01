FROM python:3.15-alpine AS base

WORKDIR /src

COPY app/requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . ./app
ENV PYTHONPATH=/src:/src/app

CMD [ "uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000" ]