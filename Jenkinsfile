pipeline {
    agent any

    environment {
        APP_NAME = 'jenkins-day3-java'
        DEPLOY_HOST = 'YOUR_DEPLOYMENT_PRIVATE_IP'
        DEPLOY_USER = 'ubuntu'
        JAR_FILE = 'jenkins-day3-java-1.0-SNAPSHOT.jar'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
                echo 'Source code downloaded'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean compile'
            }
        }

        stage('Test') {
            steps {
                sh 'mvn test'
            }
        }

        stage('Package') {
            steps {
                sh 'mvn package'
                archiveArtifacts artifacts: 'target/*.jar',
                                 fingerprint: true
            }
        }

        stage('Deploy to AWS EC2') {
            steps {
                sshagent(credentials: ['ec2-deploy-key']) {
                    sh '''
                        mkdir -p ~/.ssh
                        chmod 700 ~/.ssh

                        ssh-keyscan -H "$DEPLOY_HOST" >> ~/.ssh/known_hosts

                        ssh $DEPLOY_USER@$DEPLOY_HOST \
                        'mkdir -p ~/day5-app'

                        scp target/$JAR_FILE \
                        $DEPLOY_USER@$DEPLOY_HOST:~/day5-app/app.jar

                        ssh $DEPLOY_USER@$DEPLOY_HOST \
                        'pkill -f "[j]ava -jar ~/day5-app/app.jar" || true'

                        ssh $DEPLOY_USER@$DEPLOY_HOST \
                        'nohup java -jar ~/day5-app/app.jar > ~/day5-app/app.log 2>&1 < /dev/null &'
                    '''
                }
            }
        }
    }

    post {
        always {
            echo 'Pipeline execution completed'
        }

        success {
            echo 'Application deployed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check Console Output.'
        }
    }
}
