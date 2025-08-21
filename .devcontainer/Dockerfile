FROM mcr.microsoft.com/devcontainers/universal:2-linux
# Install the xz-utils package
# Installed mongo, flask, and django 
RUN apt-get update && \
    apt-get install -y mongodb python3-pip && \
    python3 -m pip install --no-cache-dir django flask && \
    rm -rf /var/lib/apt/lists/*