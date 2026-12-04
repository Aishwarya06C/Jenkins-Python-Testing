pipeline {
    agent any

    environment {
        VENV_DIR = '.venv'
        PYTHON = 'python3'
    }

    options {
        timestamps()
        buildDiscarder(logRotator(numToKeepStr: '15'))
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Setup Environment') {
            steps {
                sh '''
                    ${PYTHON} -m venv ${VENV_DIR}
                    . ${VENV_DIR}/bin/activate
                    python -m pip install --upgrade pip
                    if [ -f requirements.txt ]; then
                        pip install -r requirements.txt
                    fi
                    pip install pytest
                '''
            }
        }

        stage('Run Python Tests') {
            steps {
                sh '''
                    . ${VENV_DIR}/bin/activate
                    pytest --junitxml=reports/pytest-results.xml -v
                '''
            }
        }
    }

    post {
        always {
            junit allowEmptyResults: true, testResults: 'reports/pytest-results.xml'
            cleanWs(deleteDirs: true, patterns: [[pattern: '.venv/**', type: 'INCLUDE']])
        }
        success {
            echo "Python test suite passed for ${env.JOB_NAME} #${env.BUILD_NUMBER}."
        }
        failure {
            echo "Python test suite failed for ${env.JOB_NAME} #${env.BUILD_NUMBER}."
        }
    }
}
