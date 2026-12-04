FROM jenkins/jenkins:lts-jdk21

USER root
RUN jenkins-plugin-cli --plugins \
    docker-plugin \
    git \
    github \
    workflow-aggregator \
    sonar
USER jenkins
