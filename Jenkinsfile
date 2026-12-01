pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
    }

    environment {
        DOCKER_IMAGE = 'abbes02/mahdi-4ssa4-gestionprojets'
        IMAGE_TAG = "${BUILD_NUMBER}"
        DB_PASSWORD = credentials('mysql-password')
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                dir('backend') {
                    sh 'mvn clean package -DskipTests'
                }
            }
        }

        stage('Tests') {
            steps {
                dir('backend') {
                    sh 'mvn test'
                }
            }
        }
stage('SonarQube Analysis') {
    steps {
        dir('backend') {
            withSonarQubeEnv('SonarQube') {
                sh '''
                    mvn org.sonarsource.scanner.maven:sonar-maven-plugin:sonar \
                    -Dsonar.projectKey=4SSA4-MAHDI \
                    -Dsonar.projectName=4SSA4-MAHDI
                '''
            }
        }
    }
}

stage('Nexus Publish') {
    steps {
        dir('backend') {
            withCredentials([
                usernamePassword(
                    credentialsId: 'nexus-credentials',
                    usernameVariable: 'NEXUS_USER',
                    passwordVariable: 'NEXUS_PASSWORD'
                )
            ]) {
                sh '''
                    mvn -B -s ../maven-settings.xml \
                    org.apache.maven.plugins:maven-deploy-plugin:3.1.3:deploy-file \
                    -DgroupId=tn.esprit \
                    -DartifactId=backend \
                    -Dversion=1.0.0-${BUILD_NUMBER} \
                    -Dpackaging=jar \
                    -Dfile=target/backend-1.0.0.jar \
                    -DrepositoryId=nexus \
                    -Durl=http://localhost:8082/repository/maven-releases/
                '''
            }
        }
    }
}

        stage('Docker Build') {
            steps {
                dir('backend') {
                    sh 'docker build -t $DOCKER_IMAGE:$IMAGE_TAG .'
                }
            }

stage('SonarQube Analysis') {
    steps {
        dir('backend') {
            withSonarQubeEnv('SonarQube') {
                sh '''
                    mvn org.sonarsource.scanner.maven:sonar-maven-plugin:5.9.0.7382:sonar \
                    -Dsonar.projectKey=4SSA4-MAHDI \
                    -Dsonar.projectName=4SSA4-MAHDI \
                    -Dsonar.qualitygate.wait=true \
                    -Dsonar.qualitygate.timeout=300
                '''
            }
        }
    }
}
        }

        stage('Docker Push') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_TOKEN'
                    )
                ]) {
                    sh '''
                        set +x
                        echo "$DOCKER_TOKEN" | docker login -u "$DOCKER_USER" --password-stdin
                        docker push "$DOCKER_IMAGE:$IMAGE_TAG"
                    '''
                }
            }
        }
    }

    post {
        always {
            sh 'docker logout'
        }
        success {
            echo 'CI/CD Pipeline completed successfully!'
        }
        failure {
            echo 'CI/CD Pipeline failed!'
        }
    }
}
