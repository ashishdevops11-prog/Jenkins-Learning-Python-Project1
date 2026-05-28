pipeline {
    agent any

    stages {

        stage('Git Connection') {
            steps {
                 git(
                    branch: 'main',
                    url: 'https://github.com/ashishsinsinwar4-ctrl/ashu.git'
                )
            }
        }
        stage('Run Application') {
            steps {
                sh 'python3 app.py'
            }
        }

    }
}