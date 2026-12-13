properties([pipelineTriggers([pollSCM('* * * * *')])])

node {
    stage('Checkout') {
        checkout scm
    }
    stage('Build') {
        sh 'bash ./sample-app.sh'
    }
    stage('Test') {
        sh '''
            sleep 3
            curl -s http://172.16.0.10:5050/ | grep "You are calling me from"
        '''
    }
}
