pipeline {
  agent any
  triggers { pollSCM('* * * * *') }
  stages {
    stage('Build') { steps { sh 'echo "Build OK"' } }
    stage('Test') { steps { sh 'grep -q "Hola CI/CD" index.html' } }
    stage('Deploy DESARROLLO') {
      steps { sh 'mkdir -p /var/www/html/dev && cp index.html /var/www/html/dev/' }
    }
    stage('Deploy QA') {
      steps {
        input message: '¿Aprobar paso a QA?'
        sh 'mkdir -p /var/www/html/qa && cp index.html /var/www/html/qa/'
      }
    }
    stage('Deploy PRODUCCION') {
      steps {
        input message: '¿Aprobar paso a PRODUCCION?'
        sh 'mkdir -p /var/www/html/prod && cp index.html /var/www/html/prod/'
      }
    }
  }
}