# Базовый образ для devcontainer (Debian)
FROM mcr.microsoft.com/vscode/devcontainers/base:0-debian-12

# Установим Python и pip (пример)
RUN apt-get update && apt-get install -y --no-install-recommends \
    python3 python3-pip python3-venv \
  && rm -rf /var/lib/apt/lists/*

# (Опционально) можно скопировать requirements.txt и установить зависимости во время сборки:
# COPY requirements.txt /tmp/requirements.txt
# RUN pip3 install -r /tmp/requirements.txt
