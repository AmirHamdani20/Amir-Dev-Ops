pipeline {
    agent none

    options {
        skipDefaultCheckout(true)
        disableConcurrentBuilds()
    }

    triggers {
        githubPush()
    }

    environment {
        APP_IMAGE      = 'amirhamdani20/task-manager-app'
        FRONTEND_IMAGE = 'amirhamdani20/task-manager-frontend'
        CONTROL_HOST   = '13.62.101.149'
        EC2_USER       = 'ec2-user'
    }

    stages {
        stage('CI - Build, Test & SonarQube') {
            agent { label 'java-agent-template' }
            stages {
                stage('Checkout') {
                    steps {
                        echo 'Downloading project from GitHub'
                        checkout scm
                    }
                }

                stage('Build, test and package') {
                    steps {
                        sh 'mvn -B clean verify'
                    }
                    post {
                        always {
                            junit testResults: 'target/surefire-reports/*.xml', allowEmptyResults: true
                        }
                    }
                }

                stage('SonarQube analysis') {
                    steps {
                        withSonarQubeEnv('TaskManagerSonarQube') {
                            sh 'mvn -B org.sonarsource.scanner.maven:sonar-maven-plugin:3.11.0.3922:sonar -Dsonar.projectKey=task-manager'
                        }
                    }
                }
            }
            post {
                success {
                    archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
                }
            }
        }

        stage('CD - Publish & Deploy to AWS EC2') {
            agent { label 'built-in' }
            environment {
                DOCKER_HOST = 'tcp://docker-socket-proxy:2375'
            }
            stages {
                stage('Checkout & Tag') {
                    steps {
                        checkout scm
                        script {
                            def gitSha = sh(script: 'git rev-parse --short HEAD', returnStdout: true).trim()
                            env.IMAGE_TAG = "${env.BUILD_NUMBER}-${gitSha}"
                            currentBuild.displayName = "#${env.BUILD_NUMBER} (${env.IMAGE_TAG})"
                            echo "Publishing and deploying release tag: ${env.IMAGE_TAG}"
                        }
                    }
                }

                stage('Build & Push Docker Images') {
                    steps {
                        withCredentials([usernamePassword(
                            credentialsId: 'dockerhub-creds',
                            usernameVariable: 'DOCKERHUB_USER',
                            passwordVariable: 'DOCKERHUB_PASS'
                        )]) {
                            sh '''
                                set -e
                                trap 'docker logout >/dev/null 2>&1 || true' EXIT

                                echo "Building Task Manager backend image: ${APP_IMAGE}:${IMAGE_TAG}"
                                docker build -t "${APP_IMAGE}:${IMAGE_TAG}" -t "${APP_IMAGE}:latest" .

                                echo "Building Task Manager frontend image: ${FRONTEND_IMAGE}:${IMAGE_TAG}"
                                docker build -t "${FRONTEND_IMAGE}:${IMAGE_TAG}" -t "${FRONTEND_IMAGE}:latest" ./frontend

                                echo "Logging in to Docker Hub"
                                echo "${DOCKERHUB_PASS}" | docker login -u "${DOCKERHUB_USER}" --password-stdin

                                echo "Pushing images to Docker Hub"
                                docker push "${APP_IMAGE}:${IMAGE_TAG}"
                                docker push "${APP_IMAGE}:latest"
                                docker push "${FRONTEND_IMAGE}:${IMAGE_TAG}"
                                docker push "${FRONTEND_IMAGE}:latest"
                            '''
                        }
                    }
                }

                stage('Deploy to webserver2 (Control Node)') {
                    steps {
                        sshagent(credentials: ['ec2-ssh-key']) {
                            sh '''
                                set -e
                                SSH_OPTS="-o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null -o BatchMode=yes"

                                ssh $SSH_OPTS "${EC2_USER}@${CONTROL_HOST}" "mkdir -p ~/task-manager"
                                scp $SSH_OPTS docker-compose.prod.yml "${EC2_USER}@${CONTROL_HOST}:~/task-manager/docker-compose.prod.yml"

                                ssh $SSH_OPTS "${EC2_USER}@${CONTROL_HOST}" "IMAGE_TAG=${IMAGE_TAG} bash -se" <<'EOF'
set -e

if ! command -v docker >/dev/null 2>&1; then
    sudo dnf install -y docker
fi

sudo systemctl enable --now docker

if ! sudo docker compose version >/dev/null 2>&1; then
    sudo mkdir -p /usr/local/lib/docker/cli-plugins
    sudo curl -SL "https://github.com/docker/compose/releases/download/v2.29.7/docker-compose-linux-x86_64" \
        -o /usr/local/lib/docker/cli-plugins/docker-compose
    sudo chmod +x /usr/local/lib/docker/cli-plugins/docker-compose
fi

cd ~/task-manager
printf 'IMAGE_TAG=%s\n' "$IMAGE_TAG" > .env
sudo docker compose -f docker-compose.prod.yml pull
sudo docker compose -f docker-compose.prod.yml up -d --remove-orphans
sudo docker ps
EOF
                            '''
                        }
                    }
                }

                stage('Deploy to webserver3 & webserver4 via Ansible') {
                    steps {
                        sshagent(credentials: ['ec2-ssh-key']) {
                            sh '''
                                set -e
                                SSH_OPTS="-o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null -o BatchMode=yes"

                                if grep -q "REPLACE_WITH_" ansible/inventory.ini; then
                                    echo "Skipping Ansible deployment: add webserver3 and webserver4 Private IPs to ansible/inventory.ini first."
                                    exit 0
                                fi

                                echo "Installing Python and Ansible on webserver2"
                                ssh -A $SSH_OPTS "${EC2_USER}@${CONTROL_HOST}" 'bash -se' <<'EOF'
set -e
sudo dnf install -y python3 python3-pip
if [ ! -d "$HOME/ansible-venv" ]; then
    python3 -m venv "$HOME/ansible-venv"
fi
"$HOME/ansible-venv/bin/pip" install -q ansible-core
"$HOME/ansible-venv/bin/ansible" --version
EOF

                                echo "Copying Ansible inventory, playbook, and Compose file to webserver2"
                                ssh $SSH_OPTS "${EC2_USER}@${CONTROL_HOST}" "mkdir -p ~/task-manager-ansible"
                                scp $SSH_OPTS \
                                    ansible/inventory.ini \
                                    ansible/deploy.yml \
                                    docker-compose.prod.yml \
                                    "${EC2_USER}@${CONTROL_HOST}:~/task-manager-ansible/"

                                echo "Running Ansible playbook against webserver3 and webserver4"
                                ssh -A $SSH_OPTS "${EC2_USER}@${CONTROL_HOST}" "IMAGE_TAG=${IMAGE_TAG} bash -se" <<'EOF'
set -e
cd "$HOME/task-manager-ansible"
test -n "$SSH_AUTH_SOCK"
export ANSIBLE_HOST_KEY_CHECKING=False
"$HOME/ansible-venv/bin/ansible-playbook" -i inventory.ini deploy.yml -e "image_tag=${IMAGE_TAG}"
EOF
                            '''
                        }
                    }
                }
            }
        }
    }

    post {
        success {
            echo "CI/CD pipeline completed! Deployed Task Manager release ${env.IMAGE_TAG ?: 'N/A'} to AWS EC2."
        }
        failure {
            echo 'CI/CD pipeline failed. Check Jenkins Console Output.'
        }
    }
}
