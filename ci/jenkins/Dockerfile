FROM jenkins/jenkins:lts-jdk21

USER root
COPY --from=docker:27-cli /usr/local/bin/docker /usr/local/bin/docker
COPY --from=docker:27-cli /usr/local/libexec/docker/cli-plugins/docker-buildx /usr/local/libexec/docker/cli-plugins/docker-buildx

RUN apt-get update \
    && apt-get install -y --no-install-recommends openssh-client \
    && rm -rf /var/lib/apt/lists/* \
    && docker --version \
    && ssh -V

RUN jenkins-plugin-cli --plugins \
    credentials-binding \
    docker-plugin \
    git \
    github \
    sonar \
    ssh-agent \
    workflow-aggregator
USER jenkins
