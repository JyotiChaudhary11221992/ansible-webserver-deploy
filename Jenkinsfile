pipeline {
    agent any

    triggers {
        githubPush()   // fires when the GitHub webhook posts a push event
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Run Ansible Playbook') {
            steps {
                sh 'ansible-playbook -i ansible/inventory.ini ansible/site.yml'
            }
        }
    }

    post {
        success {
            echo 'Apache2 / nginx deployment completed successfully.'
        }
        failure {
            echo 'Ansible run failed - check console output.'
        }
    }
}
