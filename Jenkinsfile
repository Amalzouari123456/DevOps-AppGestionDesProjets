pipeline {
    agent any

    tools {
        maven 'M3'   // nom du Maven configuré dans Jenkins (Manage Jenkins > Tools)
    }

    triggers {
        // Déclenché par le webhook GitHub (push)
        githubPush()
    }

    options {
        timestamps()
        buildDiscarder(logRotator(numToKeepStr: '10'))
    }

    environment {
        DOCKERHUB_USER = 'amalzouari'
        IMAGE_NAME     = 'amalzouari/gestion-projets-back'
    }

    stages {
        stage('Checkout') {
            steps {
                // Récupérer le projet depuis GitHub
                git branch: 'main', url: 'https://github.com/Amalzouari123456/DevOps-AppGestionDesProjets.git'
            }
        }

        stage('Tests unitaires') {
            steps {
                dir('backend') {
                    sh 'mvn -B clean test'
                }
            }
            post {
                always {
                    junit allowEmptyResults: true, testResults: 'backend/target/surefire-reports/*.xml'
                }
            }
        }

        stage('SonarQube Analysis') {
            steps {
                dir('backend') {
                    // 'sonarqube' = nom du serveur déclaré dans Administrer Jenkins > System
                    // Jenkins injecte automatiquement l'URL et le token (credential sonar-token)
                    withSonarQubeEnv('sonarqube') {
                        sh 'mvn -B sonar:sonar -Dsonar.projectKey=gestion-projets-back -Dsonar.projectName=gestion-projets-back'
                    }
                }
            }
        }

        stage('Quality Gate') {
            steps {
                // Attend le résultat envoyé par le webhook SonarQube
                // Si le Quality Gate échoue, le pipeline s'arrête (pas de Package)
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Package') {
            steps {
                dir('backend') {
                    // Livrable (jar) généré dans backend/target
                    sh 'mvn -B package -DskipTests'
                }
            }
            post {
                success {
                    archiveArtifacts artifacts: 'backend/target/*.jar', fingerprint: true
                }
            }
        }

        stage('Build Docker Image') {
            steps {
                dir('backend') {
                    // Construction de l'image avec le Dockerfile du dossier backend
                    sh "docker build -t ${env.IMAGE_NAME}:${env.BUILD_NUMBER} -t ${env.IMAGE_NAME}:latest ."
                }
            }
        }

        stage('Push Docker Hub') {
            steps {
                // Connexion à Docker Hub avec le credential enregistré dans Jenkins
                withCredentials([usernamePassword(credentialsId: 'dockerhub-credentials',
                                                  usernameVariable: 'DH_USER',
                                                  passwordVariable: 'DH_PASS')]) {
                    sh 'echo "$DH_PASS" | docker login -u "$DH_USER" --password-stdin'
                    sh "docker push ${env.IMAGE_NAME}:${env.BUILD_NUMBER}"
                    sh "docker push ${env.IMAGE_NAME}:latest"
                }
            }
        }
    }

    post {
        always {
            sh 'docker logout || true'
        }
        failure {
            mail to: 'amalzouari55@gmail.com',
                 subject: "Échec du build : ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                 body: "La construction a échoué.\n\nJob : ${env.JOB_NAME}\nBuild : #${env.BUILD_NUMBER}\nDétails : ${env.BUILD_URL}"
        }
    }
}
