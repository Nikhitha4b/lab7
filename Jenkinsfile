pipeline{
  agent any
  stages{
    stage('Checkout source code'){
      steps{
        echo 'Pulling code from git repository'
        checkout scm
      }
    }
    stage('Build and execute script'){
      steps{
        echo 'Running first.py...'
        bat ' "C:\\Users\\Shiva Kumar\\AppData\\Local\\Microsoft\\WindowsApps\\python.exe" first.py'
      }
    }
          stage("code stability check"){
            steps{
              echo 'verification python execution...'
              bat 'echo" python script execution successful!" '
            }
          }
               }
    post{
      success{
        echo ' successfull: pipeline success'
      }
      failure{
        echo 'failure:pipeline failure'
      }
    }
  }
