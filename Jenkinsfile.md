```groovy
pipeline {
  agent any
  environment {
    GO111MODULE = 'on'
    VAULT_ADDR = credentials('vault_addr') // Jenkins credential ID
    VAULT_TOKEN = credentials('vault_token')
  }
  stages {
    stage('Checkout') {
      steps {
        checkout scm
      }
    }
    stage('Unit Tests') {
      steps {
        sh 'go test ./...'
      }
    }
    stage('Static Analysis') {
      steps {
        sh 'go vet ./...'
        sh 'staticcheck ./... || true'
      }
    }
    stage('Security Scan') {
      steps {
        sh 'gosec ./... || true'
        sh 'trivy fs --exit-code 1 --severity HIGH,CRITICAL . || true'
      }
    }
    stage('Build') {
      steps {
        sh 'docker build -t houseappfactory:latest -f Dockerfile .'
      }
    }
    stage('Deploy to Test') {
      steps {
        // Example: push to registry or deploy to test cluster
        echo 'Deploy step placeholder - configure per environment'
      }
    }
  }
  post {
    always {
      junit '**/test-results/*.xml'
      archiveArtifacts artifacts: '**/coverage.out', allowEmptyArchive: true
    }
  }
}

```