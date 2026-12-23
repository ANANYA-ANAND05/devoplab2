pipeline{
  agent any
  environment{
    REGISTRY="localhost:5000"
    IMAGE_NAME="abh-app"
  }
  stages{
    stage('1.checkout sorce code'){
      steps{
        checkout scm
      }
    }
    stage('2.Application build and test'){
      steps{
        bat '"C:/Users/ANANYA A/AppData/Local/Programs/Python/Python310/python.exe" app.py'
      }
    }
    stage('3.Build and docker image'){
      steps{
        bat "docker build -t ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} ."
      }
    }
    stage('4.push docker image'){
      steps{
        bat "docker push ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER}"
      }
    }
  }
  post{
    success{
      echo 'pipeline successful! ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} is available in both local and docker'
    }
  }
}
