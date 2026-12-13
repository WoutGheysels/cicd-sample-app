properties([pipelineTriggers([pollSCM('* * * * *')])])

node {
    stage('Checkout') {
        checkout scm
    }
    stage('Build staging') {
        sh 'bash ./sample-app.sh'
    }
    stage('Test staging') {
        sh '''
            sleep 3
            curl -s http://172.16.0.10:5050/ | grep "You are calling me from"
        '''
    }
    stage('Deploy production') {
        sshagent(['deploy-dmz010']) {
            sh '''
                SSH="ssh -o StrictHostKeyChecking=no deploy@192.0.2.10"
                docker save sampleapp | $SSH docker load
                $SSH "docker rm -f samplerunning || true"
                $SSH "docker run -d --name samplerunning --restart unless-stopped -p 127.0.0.1:5050:5050 sampleapp"
            '''
        }
    }
}
