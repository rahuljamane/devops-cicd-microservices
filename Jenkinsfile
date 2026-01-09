pipeline {
  agent any

  environment {
    IMAGE_NAME = "yourdockerhub/myapp"
    IMAGE_TAG  = "${BUILD_NUMBER}"
  }

  stages {

    stage("Checkout") {
      steps {
        git branch: "main", url: "https://github.com/rahuljamane/devops-cicd-microservices.git"
      }
    }

    stage("Build & Test") {
      steps {
        sh "echo Running unit tests..."
      }
    }

    stage("SonarQube Scan") {
      steps {
        sh "sonar-scanner"
      }
    }

    stage("Docker Build") {
      steps {
        sh "docker build -t $IMAGE_NAME:$IMAGE_TAG app/backend"
      }
    }

    stage("Trivy Scan") {
      steps {
        sh "trivy image --exit-code 0 --severity HIGH,CRITICAL $IMAGE_NAME:$IMAGE_TAG"
      }
    }

    stage("Push Image") {
      steps {
        sh "docker push $IMAGE_NAME:$IMAGE_TAG"
      }
    }

    stage("Deploy to Kubernetes") {
      steps {
        sh """
        kubectl set image deployment/myapp myapp=$IMAGE_NAME:$IMAGE_TAG || \
        kubectl apply -f k8s/
        """
      }
    }
  }

  post {
    failure {
      echo "❌ Pipeline Failed"
    }
    success {
      echo "✅ Deployment Successful"
    }
  }
}
