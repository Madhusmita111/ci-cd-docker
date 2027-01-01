pipleine{
  agent any
  stages{
    stage('Build Docker image'){
      steps{
        sh 'docker build -t ci-demo-app .'
      }
    }
    stage('Run Container'){
      steps{
        sh 'docker run --rm ci-demo-app'
      }
    }
  }
}
