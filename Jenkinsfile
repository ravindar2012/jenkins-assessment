pipeline{
  agent {
      label 'ubuntu-agent'
  }
    stages{
      stage('build'){
        steps{
          echo 'building application'
          sh 'echo Hello World from pipeline > output.txt'
        }
      }
      stage('test'){
        steps{
          echo 'Testing application'
        }
      }
    }
  post{
    always{
        archiveArtifacts artifacts: 'output.txt'
    }
  }
}
