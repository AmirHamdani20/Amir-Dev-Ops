FROM jenkins/jenkins:lts-jdk21

USER root
RUN apt-get update \
    && apt-get install -y --no-install-recommends docker.io openssh-client \
    && rm -rf /var/lib/apt/lists/*

RUN jenkins-plugin-cli --plugins \
    credentials-binding \
    docker-plugin \
    git \
    github \
    sonar \
    ssh-agent \
    workflow-aggregator
USER jenkins
