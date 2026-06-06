pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                git 'https://github.com/USERNAME/REPO.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                sh '''
                python3 -m venv venv
                . venv/bin/activate
                pip install -r requirements.txt
                '''
            }
        }

        stage('Start Application') {
            steps {
                sh '''
                . venv/bin/activate
                nohup python app.py > app.log 2>&1 &
                sleep 10
                '''
            }
        }

        stage('Run Locust Test') {
            steps {
                sh '''
                . venv/bin/activate
                locust -f locustfile.py \
                --host=http://127.0.0.1:5000 \
                --users 50 \
                --spawn-rate 5 \
                --run-time 1m \
                --headless
                '''
            }
        }
    }
}