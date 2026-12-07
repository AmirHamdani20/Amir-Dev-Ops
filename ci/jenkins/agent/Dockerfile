FROM maven:3.9-eclipse-temurin-21

RUN apt-get update \
    && apt-get install -y --no-install-recommends git \
    && rm -rf /var/lib/apt/lists/*

RUN mkdir -p /home/jenkins/agent

CMD ["sh", "-c", "while true; do sleep 3600; done"]
