pipeline {
  agent any
  environment {
    AWS_REGION = 'ap-south-1'                  // change if needed
    ECR_REGISTRY = "${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com"
    ECR_REPO = "springboot-demo"
    EKS_CLUSTER = "my-eks-cluster"
    IMAGE_TAG = "${env.BUILD_NUMBER}"
  }
  stages {
    stage('Checkout') {
      steps { checkout scm }
    }

    stage('Build (Maven)') {
      steps {
        sh 'mvn -B -DskipTests package'
      }
    }

    stage('Docker build & push to ECR') {
      steps {
        withCredentials([usernamePassword(credentialsId: 'aws-creds', usernameVariable: 'AWS_ACCESS_KEY_ID', passwordVariable: 'AWS_SECRET_ACCESS_KEY')]) {
          sh '''
            # configure AWS CLI
            aws configure set aws_access_key_id $AWS_ACCESS_KEY_ID
            aws configure set aws_secret_access_key $AWS_SECRET_ACCESS_KEY
            aws configure set region $AWS_REGION

            # login to ECR
            aws ecr get-login-password --region $AWS_REGION | docker login --username AWS --password-stdin ${ECR_REGISTRY}

            # build and push image
            docker build -t ${ECR_REPO}:${IMAGE_TAG} .
            docker tag ${ECR_REPO}:${IMAGE_TAG} ${ECR_REGISTRY}/${ECR_REPO}:${IMAGE_TAG}
            docker push ${ECR_REGISTRY}/${ECR_REPO}:${IMAGE_TAG}
          '''
        }
      }
    }

    stage('Deploy to EKS') {
      steps {
        withCredentials([usernamePassword(credentialsId: 'aws-creds', usernameVariable: 'AWS_ACCESS_KEY_ID', passwordVariable: 'AWS_SECRET_ACCESS_KEY')]) {
          sh '''
            aws configure set aws_access_key_id $AWS_ACCESS_KEY_ID
            aws configure set aws_secret_access_key $AWS_SECRET_ACCESS_KEY
            aws configure set region $AWS_REGION

            # update kubeconfig for the cluster
            aws eks update-kubeconfig --name ${EKS_CLUSTER} --region ${AWS_REGION}

            # try to update image; if deployment doesn't exist, apply manifests
            kubectl set image deployment/springboot-deployment springboot-container=${ECR_REGISTRY}/${ECR_REPO}:${IMAGE_TAG} --record || kubectl apply -f k8s/
          '''
        }
      }
    }
  }
  post {
    always {
      echo "Finished pipeline"
    }
  }
}

