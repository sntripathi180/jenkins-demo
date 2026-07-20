pipeline {
    agent any

    parameters {
        choice(name: 'ENVIRONMENT', choices: ['dev', 'staging', 'prod'], description: 'Target environment')
        string(name: 'IMAGE_TAG', defaultValue: '', description: 'Leave empty to auto-generate (build#-gitsha). For rollback, enter an existing tag from ECR.')
        booleanParam(name: 'DEPLOY', defaultValue: true, description: 'Deploy after pushing images?')
        booleanParam(name: 'BUILD_FRONTEND', defaultValue: true, description: 'Build/push frontend image?')
        booleanParam(name: 'BUILD_BACKEND', defaultValue: true, description: 'Build/push backend image?')
        booleanParam(name: 'ROLLBACK', defaultValue: false, description: 'Rollback only — skip build, just redeploy IMAGE_TAG')
    }

    environment {
        AWS_REGION    = 'ap-south-1'
        ECR_REGISTRY  = '969433238314.dkr.ecr.ap-south-1.amazonaws.com'
        FRONTEND_REPO = 'myapp-frontend'
        BACKEND_REPO  = 'myapp-backend'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Set Image Tag') {
            steps {
                script {
                    if (params.ROLLBACK) {
                        if (!params.IMAGE_TAG?.trim()) {
                            error("ROLLBACK requires IMAGE_TAG to be set to an existing ECR tag.")
                        }
                        env.FINAL_TAG = params.IMAGE_TAG
                    } else {
                        def gitSha = sh(script: "git rev-parse --short HEAD", returnStdout: true).trim()
                        env.FINAL_TAG = params.IMAGE_TAG?.trim() ? params.IMAGE_TAG : "${env.BUILD_NUMBER}-${gitSha}"
                    }
                    echo "Using image tag: ${env.FINAL_TAG}"
                }
            }
        }

        stage('ECR Login') {
            steps {
                sh """
                    aws ecr get-login-password --region ${AWS_REGION} \
                    | docker login --username AWS --password-stdin ${ECR_REGISTRY}
                """
            }
        }

        stage('Build & Push Frontend') {
            when {
                allOf {
                    expression { return params.BUILD_FRONTEND }
                    expression { return !params.ROLLBACK }
                }
            }
            steps {
                dir('frontend') {
                    sh """
                        docker build -t ${ECR_REGISTRY}/${FRONTEND_REPO}:${FINAL_TAG} .
                        docker tag ${ECR_REGISTRY}/${FRONTEND_REPO}:${FINAL_TAG} ${ECR_REGISTRY}/${FRONTEND_REPO}:latest-${params.ENVIRONMENT}
                        docker push ${ECR_REGISTRY}/${FRONTEND_REPO}:${FINAL_TAG}
                        docker push ${ECR_REGISTRY}/${FRONTEND_REPO}:latest-${params.ENVIRONMENT}
                    """
                }
            }
        }

        stage('Build & Push Backend') {
            when {
                allOf {
                    expression { return params.BUILD_BACKEND }
                    expression { return !params.ROLLBACK }
                }
            }
            steps {
                dir('backend') {
                    sh """
                        docker build -t ${ECR_REGISTRY}/${BACKEND_REPO}:${FINAL_TAG} .
                        docker tag ${ECR_REGISTRY}/${BACKEND_REPO}:${FINAL_TAG} ${ECR_REGISTRY}/${BACKEND_REPO}:latest-${params.ENVIRONMENT}
                        docker push ${ECR_REGISTRY}/${BACKEND_REPO}:${FINAL_TAG}
                        docker push ${ECR_REGISTRY}/${BACKEND_REPO}:latest-${params.ENVIRONMENT}
                    """
                }
            }
        }

        stage('Verify Image Exists (Rollback safety check)') {
            when { expression { return params.ROLLBACK } }
            steps {
                sh """
                    aws ecr describe-images --repository-name ${FRONTEND_REPO} --image-ids imageTag=${FINAL_TAG} --region ${AWS_REGION}
                    aws ecr describe-images --repository-name ${BACKEND_REPO} --image-ids imageTag=${FINAL_TAG} --region ${AWS_REGION}
                """
            }
        }

        stage('Deploy') {
            when { expression { return params.DEPLOY } }
            steps {
                sshagent(credentials: ['deploy-server-ssh']) {
                    sh """
                        # Ensure the target directory exists
                        ssh -o StrictHostKeyChecking=no ec2-user@${params.ENVIRONMENT}-server 'sudo mkdir -p /opt/myapp && sudo chown ec2-user:ec2-user /opt/myapp'
                        # Copy the latest docker-compose.yml from repo to deploy server
                        scp -o StrictHostKeyChecking=no docker-compose.yml ec2-user@${params.ENVIRONMENT}-server:/opt/myapp/docker-compose.yml

                        # Deploy using the copied file
                        ssh -o StrictHostKeyChecking=no ec2-user@${params.ENVIRONMENT}-server '
                        aws ecr get-login-password --region ${AWS_REGION} | docker login --username AWS --password-stdin ${ECR_REGISTRY} &&
                        export ECR_REGISTRY=${ECR_REGISTRY} &&
                        export FRONTEND_REPO=${FRONTEND_REPO} &&
                        export BACKEND_REPO=${BACKEND_REPO} &&
                        export IMAGE_TAG=${FINAL_TAG} &&
                        cd /opt/myapp &&
                        docker compose pull &&
                        docker compose up -d
                        '
                    """
                }
            }
        }
    }

    post {
        success {
            echo "Build/Deploy ${FINAL_TAG} completed for ${params.ENVIRONMENT} (rollback=${params.ROLLBACK})"
        }
        failure {
            echo "Pipeline failed for ${params.ENVIRONMENT}"
        }
    }
}