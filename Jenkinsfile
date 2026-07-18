pipeline {
  agent any
  options {
    buildDiscarder(logRotator(numToKeepStr: '5'))
  }
  stages {
    stage('Build') {
      steps {
        sh './gradlew clean check --no-daemon'
      }
    }
    stage('cat readme') {
      when {
        branch "fix-*"
      }
      steps {
        sh "cat README.md"
      }
    }
  }
  
}
