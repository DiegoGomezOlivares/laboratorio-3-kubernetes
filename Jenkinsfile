pipeline {
    agent {
        kubernetes {
            cloud 'kubernetes-docker-desktop'
            namespace 'jenkins'
            yamlFile 'agent.yaml'
            defaultContainer 'node'
        }
    }

    environment {
        IMAGE_NAME = 'diegodeko/laboratorio-3'
        IMAGE_TAG = 'diego-gomez'
        K8S_NAMESPACE = 'ns-diego-gomez'
    }

    stages {
        stage('install') {
            steps {
                container('node') {
                    sh 'corepack enable'
                    sh 'corepack prepare pnpm@9 --activate'
                    sh 'pnpm install --frozen-lockfile'
                }
            }
        }

        stage('test') {
            steps {
                container('node') {
                    sh 'pnpm exec jest --runInBand'
                }
            }
        }

        stage('build') {
            steps {
                container('docker') {
                    sh 'docker version'
                    sh 'docker build -t ${IMAGE_NAME}:${IMAGE_TAG} .'
                }
            }
        }

        stage('push') {
            steps {
                container('docker') {
                    withCredentials([usernamePassword(credentialsId: 'dockerhub-credentials', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                        sh 'echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin'
                        sh 'docker push ${IMAGE_NAME}:${IMAGE_TAG}'
                        sh 'docker logout'
                    }
                }
            }
        }

        stage('deploy') {
            steps {
                container('kubectl') {
                    sh 'kubectl apply -f entrega.yaml'
                    sh 'kubectl rollout status deployment/app-diego-gomez -n ${K8S_NAMESPACE} --timeout=180s'
                }
            }
        }
    }
}
