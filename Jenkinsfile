pipeline {
  agent any
  stages {
    stage('Plan') {
      steps {
        echo 'To plan a development'
      }
    }

    stage('code') {
      steps {
        echo 'to code for a development'
      }
    }

    stage('Build') {
      parallel {
        stage('Build') {
          steps {
            echo 'to buid a application'
          }
        }

        stage('Test') {
          steps {
            echo 'To test a development'
          }
        }

        stage('Deploy') {
          steps {
            echo 'to deploy a app'
          }
        }

        stage('Release') {
          steps {
            echo 'to release a app to production'
          }
        }

      }
    }

  }
}