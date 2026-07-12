pipeline {

    agent any

    stages {

        stage('Checkout') {

            steps {

                git 'https://github.com/username/sample-java-app.git'

            }

        }

        stage('Build') {

            steps {

                sh 'mvn clean package'

            }

        }

        stage('Test') {

            steps {

                sh 'mvn test'

            }

        }

        stage('Docker Build') {

            steps {

                sh 'docker build -t sample-app .'

            }

        }

        stage('Run') {

            steps {

                sh 'docker run -d -p 8081:8080 sample-app'

            }

        }

    }

}
