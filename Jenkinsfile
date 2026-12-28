```groovy
pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
        timeout(time: 30, unit: 'MINUTES')
    }

    environment {
        BACKEND_IMAGE  = 'hv754310/ak-const-backend'
        FRONTEND_IMAGE = 'hv754310/ak-const-frontend'

        APP_HOST = '172.31.0.109'
        APP_USER = 'ubuntu'
    }

    stages {

        // STAGE 1: CHECKOUT SOURCE CODE

        stage('Checkout') {
            steps {
                checkout scm

                script {
                    env.IMAGE_TAG = sh(
                        script: 'git rev-parse HEAD',
                        returnStdout: true
                    ).trim()
                }

                echo "Building images for commit: ${IMAGE_TAG}"
            }
        }


        // STAGE 2: BUILD DOCKER IMAGES

        stage('Build Docker Images') {
            steps {
                sh '''
                    docker build \
                        -t ${BACKEND_IMAGE}:${IMAGE_TAG} \
                        -t ${BACKEND_IMAGE}:latest \
                        ./backend

                    docker build \
                        -t ${FRONTEND_IMAGE}:${IMAGE_TAG} \
                        -t ${FRONTEND_IMAGE}:latest \
                        ./frontend
                '''
            }
        }


        // STAGE 3: PUSH IMAGES TO DOCKER HUB

        stage('Push Images to Docker Hub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DOCKERHUB_USER',
                        passwordVariable: 'DOCKERHUB_TOKEN'
                    )
                ]) {
                    sh '''
                        set +x

                        echo "$DOCKERHUB_TOKEN" | docker login \
                            -u "$DOCKERHUB_USER" \
                            --password-stdin

                        docker push ${BACKEND_IMAGE}:${IMAGE_TAG}
                        docker push ${BACKEND_IMAGE}:latest

                        docker push ${FRONTEND_IMAGE}:${IMAGE_TAG}
                        docker push ${FRONTEND_IMAGE}:latest

                        docker logout
                    '''
                }
            }
        }


        // STAGE 4: DEPLOY TO APPLICATION EC2

        stage('Deploy to Application EC2') {
            steps {
                sh '''
                    ssh -i /var/lib/jenkins/ak-jenkins-deploy \
                        -o IdentitiesOnly=yes \
                        -o BatchMode=yes \
                        -o StrictHostKeyChecking=yes \
                        ${APP_USER}@${APP_HOST} \
                        "DEPLOY_TAG=${IMAGE_TAG} bash -s" <<'REMOTE_SCRIPT'

set -e

BACKEND_IMAGE="hv754310/ak-const-backend"
FRONTEND_IMAGE="hv754310/ak-const-frontend"

BACKEND_CONTAINER="ak-back-cont"
FRONTEND_CONTAINER="ak-front-cont"

NETWORK="ak_ak-private"
ENV_FILE="/home/ubuntu/ak/backend/.env"


echo "===================================="
echo "Running deployment preflight checks"
echo "===================================="

test -s "$ENV_FILE" || {
    echo "ERROR: Backend environment file is missing or empty."
    exit 1
}

docker network inspect "$NETWORK" >/dev/null || {
    echo "ERROR: Application Docker network does not exist."
    exit 1
}

docker inspect "$BACKEND_CONTAINER" >/dev/null || {
    echo "ERROR: Existing backend container not found."
    exit 1
}

docker inspect "$FRONTEND_CONTAINER" >/dev/null || {
    echo "ERROR: Existing frontend container not found."
    exit 1
}

echo "Preflight checks passed."


echo "===================================="
echo "Saving current application images"
echo "===================================="

OLD_BACKEND=$(docker inspect --format='{{.Image}}' "$BACKEND_CONTAINER")
OLD_FRONTEND=$(docker inspect --format='{{.Image}}' "$FRONTEND_CONTAINER")


echo "===================================="
echo "Pulling new Docker images"
echo "===================================="

docker pull "${BACKEND_IMAGE}:${DEPLOY_TAG}"
docker pull "${FRONTEND_IMAGE}:${DEPLOY_TAG}"


echo "===================================="
echo "Stopping existing containers"
echo "===================================="

docker rm -f "$BACKEND_CONTAINER" "$FRONTEND_CONTAINER"


# ROLLBACK FUNCTION

rollback() {

    echo "===================================="
    echo "DEPLOYMENT FAILED - STARTING ROLLBACK"
    echo "===================================="

    docker rm -f "$BACKEND_CONTAINER" "$FRONTEND_CONTAINER" 2>/dev/null || true

    ROLLBACK_FAILED=0

    echo "Restoring previous backend..."

    docker run -d \
        --name "$BACKEND_CONTAINER" \
        --network "$NETWORK" \
        --network-alias backend \
        --restart unless-stopped \
        --env-file "$ENV_FILE" \
        -e PORT=5000 \
        -e NODE_ENV=production \
        "$OLD_BACKEND" || ROLLBACK_FAILED=1


    echo "Restoring previous frontend..."

    docker run -d \
        --name "$FRONTEND_CONTAINER" \
        --network "$NETWORK" \
        --network-alias frontend \
        --restart unless-stopped \
        -p 80:80 \
        "$OLD_FRONTEND" || ROLLBACK_FAILED=1


    if [ "$ROLLBACK_FAILED" -eq 0 ]; then
        echo "Previous containers have been restored."
        echo "Please verify application health."
    else
        echo "WARNING: Rollback was incomplete."
        echo "Manual intervention is required."
    fi
}


# START NEW BACKEND

echo "===================================="
echo "Starting new backend container"
echo "===================================="

if ! docker run -d \
    --name "$BACKEND_CONTAINER" \
    --network "$NETWORK" \
    --network-alias backend \
    --restart unless-stopped \
    --env-file "$ENV_FILE" \
    -e PORT=5000 \
    -e NODE_ENV=production \
    "${BACKEND_IMAGE}:${DEPLOY_TAG}"; then

    rollback
    exit 1
fi


# START NEW FRONTEND

echo "===================================="
echo "Starting new frontend container"
echo "===================================="

if ! docker run -d \
    --name "$FRONTEND_CONTAINER" \
    --network "$NETWORK" \
    --network-alias frontend \
    --restart unless-stopped \
    -p 80:80 \
    "${FRONTEND_IMAGE}:${DEPLOY_TAG}"; then

    rollback
    exit 1
fi


# APPLICATION HEALTH CHECK

echo "===================================="
echo "Checking application health"
echo "===================================="

HEALTHY=0

for attempt in $(seq 1 12); do

    if docker exec "$FRONTEND_CONTAINER" \
        wget -qO- http://127.0.0.1/api/health >/dev/null 2>&1; then

        HEALTHY=1
        break
    fi

    echo "Health check attempt ${attempt}/12 failed."
    echo "Waiting 5 seconds..."

    sleep 5
done


if [ "$HEALTHY" -ne 1 ]; then

    echo "Application health check failed."

    rollback
    exit 1
fi


echo "===================================="
echo "DEPLOYMENT SUCCESSFUL"
echo "===================================="

docker ps --filter "name=ak-back"

REMOTE_SCRIPT
                '''
            }
        }
    }


    // POST-BUILD ACTIONS

    post {

        success {
            echo 'CI/CD pipeline completed successfully.'
        }

        failure {
            echo 'CI/CD pipeline failed. Check the stage logs.'
        }

        always {
            echo 'Pipeline execution finished.'
        }
    }
}

