pipeline {
    agent {
        label 'docker'
    }

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    environment {
        IMAGE_NAME = 'jenkins-aws-docker-lab'
        CONTAINER_NAME = 'jenkins-ci-test'
        DEPLOY_USER = 'jenkins'
        DEPLOY_HOST = '44.219.110.233' // elastic ip of ec2 instance
        APP_PORT = '3000'
        APP_NAME = 'node-cicd'
        DOCKERHUB_USERNAME = '354arjun'
        AWS_REGION = 'us-east-1'
        AWS_ACCOUNT_ID = '084149021663'
        ECR_REPOSITORY = 'jenkins-pipeline-production-app'
        ECS_CLUSTER = 'jenkins-production-app'
        ECS_SERVICE = 'jenkins-production-app-TD-service-v056jzpn'
        ECS_CONTAINER_NAME = 'node-app'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Verify Agent') {
            steps {
                sh '''
                    echo "Running on: $(hostname)"
                    whoami
                    git --version
                    docker --version
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build \
                      -t ${IMAGE_NAME}:${BUILD_NUMBER} \
                      -t ${IMAGE_NAME}:latest .
                '''
            }
        }

        stage('Run Container Test') {
            steps {
                sh '''
                    set -eu

                    docker rm -f ${CONTAINER_NAME} 2>/dev/null || true

                    docker run -d \
                      --name ${CONTAINER_NAME} \
                      -p 127.0.0.1:${APP_PORT}:${APP_PORT} \
                      ${IMAGE_NAME}:${BUILD_NUMBER}

                    trap 'docker rm -f ${CONTAINER_NAME} >/dev/null 2>&1 || true' EXIT

                    for i in $(seq 1 15); do
                        if curl -fsS http://127.0.0.1:${APP_PORT}/; then
                            echo "Application health check passed"
                            exit 0
                        fi

                        sleep 2
                    done

                    echo "Application health check failed"
                    docker logs ${CONTAINER_NAME}
                    exit 1
                '''
            }
        }

        stage('push to docker hub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub', usernameVariable: 'DOCKER_USERNAME', passwordVariable: 'DOCKER_PASSWORD')]) {
                    sh '''
                        echo "${DOCKER_PASSWORD}" | docker login -u "${DOCKER_USERNAME}" --password-stdin
                        docker tag ${IMAGE_NAME}:${BUILD_NUMBER} ${DOCKER_USERNAME}/${IMAGE_NAME}:${BUILD_NUMBER}
                        docker tag ${IMAGE_NAME}:${BUILD_NUMBER} ${DOCKER_USERNAME}/${IMAGE_NAME}:latest
                        docker push ${DOCKER_USERNAME}/${IMAGE_NAME}:${BUILD_NUMBER}
                        docker push ${DOCKER_USERNAME}/${IMAGE_NAME}:latest
                    '''
                }
            }
        }

        stage('push to ECR'){
            steps {
                sh '''
                    aws ecr get-login-password --region ${AWS_REGION} | docker login --username AWS --password-stdin ${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com
                    docker tag ${IMAGE_NAME}:${BUILD_NUMBER} ${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com/${ECR_REPOSITORY}:${BUILD_NUMBER}
                    docker push ${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com/${ECR_REPOSITORY}:${BUILD_NUMBER}
                
                 '''
            }
        }

        stage('Deploy to ECS Fargate') {
            steps {
                sh '''
                    set -e

                    ECR_IMAGE="${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com/${ECR_REPOSITORY}:${BUILD_NUMBER}"

                    echo "Fetching current ECS task definition..."

                    aws ecs describe-task-definition \
                        --task-definition jenkins-production-app-TD \
                        --region ${AWS_REGION} \
                        --query taskDefinition > task-definition.json

                    echo "Updating container image..."

                    jq --arg IMAGE "$ECR_IMAGE" \
                    --arg CONTAINER "$ECS_CONTAINER_NAME" '
                        .containerDefinitions |= map(
                            if .name == $CONTAINER
                            then .image = $IMAGE
                            else .
                            end
                        )
                        | del(
                            .taskDefinitionArn,
                            .revision,
                            .status,
                            .requiresAttributes,
                            .compatibilities,
                            .registeredAt,
                            .registeredBy,
                            .deregisteredAt
                        )
                    ' task-definition.json > new-task-definition.json

                    echo "Registering new task definition revision..."

                    NEW_TASK_DEF=$(aws ecs register-task-definition \
                        --cli-input-json file://new-task-definition.json \
                        --region ${AWS_REGION} \
                        --query 'taskDefinition.taskDefinitionArn' \
                        --output text)

                    echo "New task definition: $NEW_TASK_DEF"

                    echo "Updating ECS service..."

                    aws ecs update-service \
                        --cluster ${ECS_CLUSTER} \
                        --service ${ECS_SERVICE} \
                        --task-definition "$NEW_TASK_DEF" \
                        --region ${AWS_REGION}

                    echo "Waiting for ECS service stability..."

                    aws ecs wait services-stable \
                        --cluster ${ECS_CLUSTER} \
                        --services ${ECS_SERVICE} \
                        --region ${AWS_REGION}

                    echo "ECS deployment completed successfully."
                '''
            }
        }

        stage('Deploy to AWS EC2') {
            steps {
                sshagent(credentials: ['deployement-instance-ssh']) {
                    
                    sh """
                        ssh -o StrictHostKeyChecking=no -o BatchMode=yes ${DEPLOY_USER}@${DEPLOY_HOST} bash -s << 'EOF'
                            set -e

                            IMAGE="${DOCKERHUB_USERNAME}/${IMAGE_NAME}:${BUILD_NUMBER}"
                            PORT="${APP_PORT}"
                            APP="${APP_NAME}"

                            echo "Pulling Docker image: \$IMAGE"
                            docker pull "\$IMAGE"

                            echo "Stopping and removing existing container: \$APP"
                            docker rm -f "\$APP" 2>/dev/null || true

                            echo "Starting new container: \$APP"
                            docker run -d \\
                                --name "\$APP" \\
                                --restart unless-stopped \\
                                -p 80:"\$PORT" \\
                                "\$IMAGE"

                            echo "Deployment completed successfully."
                            docker ps --filter "name=\$APP" --format "table {{.Names}}\\t{{.Status}}\\t{{.Ports}}"
EOF
                    """
                }
            }
        }
    }

    post {
        always {
            sh '''
                docker rm -f ${CONTAINER_NAME} 2>/dev/null || true
            '''
        }

        success {
            echo 'Docker CI pipeline completed successfully.'
        }

        failure {
            echo 'Docker CI pipeline failed. Review the console output.'
        }
    }
}