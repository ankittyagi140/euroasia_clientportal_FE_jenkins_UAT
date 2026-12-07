/**
 * Stage CI for EuroAsia One (client portal v2 FE).
 * Modelled on the Jenkinsfile of the deployed client-portal-fe (euroasia_clientportal_FE_jenkins_UAT)
 * and on Jenkinsfile.stage of the v2 API (client-portal-be, euroasiasci_clientportal_BE).
 *
 * Script Path  : Jenkinsfile.stage
 * Credentials  : github-pat (checkout), ghcr-token (push to GHCR), the same IDs as the existing jobs.
 *
 * Builds ghcr.io/euroasiasci/client-portal-fe, then triggers the platform deploy job with APPLICATION=client-portal-fe,
 * which runs compose/dev/client-portal-fe.yml from Euroasia_inspection_infrastructure on the shared dev VM
 * (the one running the Inspection stack):
 *   FE   https://one.dev.euroasiasci.com      (host nginx -> 127.0.0.1:3003 -> container :8080)
 *   API  https://one.api.dev.euroasiasci.com  (client-portal-be)
 * webpack builds the bundle for FE_APP_ENV: the API URL and Entra IDs come from .env.stage in the app repo.
 * TODO before the first run: confirm REPO_URL and GIT_BRANCH.
 */

pipeline {

    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
        timeout(time: 45, unit: 'MINUTES')
        buildDiscarder(logRotator(numToKeepStr: '30'))
        skipDefaultCheckout(true)
    }

    environment {
        APP_NAME        = "client-portal-fe"
        REPO_URL        = "https://github.com/ankittyagi140/euroasia_clientportal_FE.git"
        GIT_BRANCH      = "dev"
        DOCKER_BUILDKIT = "1"
        DOCKERFILE      = "Dockerfile"
        NODE_IMAGE      = "node:24-alpine"

        // webpack build mode: selects .env.stage (API https://one.api.dev.euroasiasci.com/api/v1, Entra IDs).
        // To override one value for a single build, add e.g. --build-arg VITE_API_BASE_URL=... to docker build.
        FE_APP_ENV      = "stage"

        REGISTRY        = "ghcr.io/euroasiasci"
        IMAGE           = "${REGISTRY}/${APP_NAME}"
        IMAGE_TAG       = "${BUILD_NUMBER}"
        // The platform job deploys to "dev" (the shared dev / stage VM); the image is also tagged :dev.
        ENV_TAG         = "dev"
        PLATFORM_JOB    = "EUROASIA_SCI_CLIENT_PORTAL/Euroasia_Inspection/Euroasia_inspection_Infra/Euroasia_inspection_Infra"
    }

    stages {

        stage('Checkout') {
            steps {
                git(
                    branch: GIT_BRANCH,
                    credentialsId: 'github-pat',
                    url: REPO_URL
                )
                script {
                    env.GIT_SHA = sh(script: 'git rev-parse --short HEAD', returnStdout: true).trim()
                }
            }
        }

        // Runs in a throwaway Node container, so the Jenkins agent's own Node version does not matter
        // (webpack 5 / Vitest 5 / TypeScript 7 need a recent Node).
        stage('Typecheck & Unit Test') {
            steps {
                sh '''
                set -eux
                CI_CONTAINER="client-portal-fe-ci-${BUILD_NUMBER}"
                docker rm -f "${CI_CONTAINER}" >/dev/null 2>&1 || true
                cleanup() { docker rm -f "${CI_CONTAINER}" >/dev/null 2>&1 || true; }
                trap cleanup EXIT
                docker run -d --name "${CI_CONTAINER}" -w /workspace "${NODE_IMAGE}" sleep infinity
                docker cp "$PWD/." "${CI_CONTAINER}:/workspace"
                docker exec "${CI_CONTAINER}" sh -c "npm ci && npm run typecheck && npm test"
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                set -eux
                docker build \
                    --pull \
                    --build-arg BUILDKIT_INLINE_CACHE=1 \
                    --build-arg APP_ENV=${FE_APP_ENV} \
                    --label org.opencontainers.image.version=${BUILD_NUMBER} \
                    --label org.opencontainers.image.revision=${GIT_SHA} \
                    --label org.opencontainers.image.source=${REPO_URL} \
                    --label org.opencontainers.image.title=${APP_NAME} \
                    -f ${DOCKERFILE} \
                    -t ${IMAGE}:${IMAGE_TAG} \
                    -t ${IMAGE}:${ENV_TAG} \
                    .
                '''
            }
        }

        stage('Smoke Test Image') {
            steps {
                sh '''
                set -eux
                SMOKE_CONTAINER="client-portal-fe-smoke-${BUILD_NUMBER}"
                docker rm -f "${SMOKE_CONTAINER}" >/dev/null 2>&1 || true
                cleanup() { docker rm -f "${SMOKE_CONTAINER}" >/dev/null 2>&1 || true; }
                trap cleanup EXIT
                docker run -d --name "${SMOKE_CONTAINER}" ${IMAGE}:${IMAGE_TAG}
                for i in $(seq 1 15); do
                    docker exec "${SMOKE_CONTAINER}" wget -qO- http://127.0.0.1:8080/health && break
                    sleep 2
                done
                docker exec "${SMOKE_CONTAINER}" wget -qO- http://127.0.0.1:8080/health
                docker exec "${SMOKE_CONTAINER}" wget -qO- http://127.0.0.1:8080/admin | grep -q '<div id="root">'
                '''
            }
        }

        stage('Login GHCR') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'ghcr-token',
                        usernameVariable: 'GHCR_USER',
                        passwordVariable: 'GHCR_TOKEN'
                    )
                ]) {
                    sh '''
                    echo "${GHCR_TOKEN}" | docker login ghcr.io --username "${GHCR_USER}" --password-stdin
                    '''
                }
            }
        }

        stage('Push Docker Image') {
            steps {
                sh '''
                set -eux
                docker push ${IMAGE}:${IMAGE_TAG}
                docker push ${IMAGE}:${ENV_TAG}
                '''
            }
        }

        stage('Trigger Platform Deployment') {
            steps {
                script {
                    echo "Triggering Platform Deployment (stage) for ${APP_NAME}..."
                    build(
                        job: PLATFORM_JOB,
                        wait: true,
                        propagate: true,
                        parameters: [
                            string(name: 'APPLICATION', value: APP_NAME),
                            string(name: 'IMAGE_TAG', value: IMAGE_TAG),
                            string(name: 'ENVIRONMENT', value: ENV_TAG)
                        ]
                    )
                }
            }
        }
    }

    post {
        success {
            echo "EuroAsia One FE CI successful (stage): ${IMAGE}:${IMAGE_TAG} from ${GIT_BRANCH}@${GIT_SHA}"
        }
        failure {
            echo "EuroAsia One FE CI failed (stage): build ${BUILD_NUMBER}. If it failed after the push, check the platform deployment logs."
        }
        always {
            sh 'docker logout ghcr.io || true'
            cleanWs()
        }
    }
}
