pipeline {
    agent any

    stages {

        stage('Show Files') {
            steps {
                sh 'ls'
            }
        }

        stage('Run Java Program') {
            steps {
                sh 'javac Hello.java'
                sh 'java Hello'
            }
        }

        stage('Run Python Program') {
            steps {
                sh 'python3 hello.py'
            }
        }

        stage('Read Text File') {
            steps {
                sh 'cat info.txt'
            }
        }
    }
}
