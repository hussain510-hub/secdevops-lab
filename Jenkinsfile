pipeline {
  agent any
  stages {
    stage('Build') {
      steps {
        echo 'Building...'
      }
    }
    stage('Test') {
      steps {
        sh 'snyk test'
        sh 'npm install'
        sh 'npm test'
      }
    }
    stage('Deploy') {
      steps {
        echo 'Deploying...'
        sh 'npm start'
      }
    }
  }
}
