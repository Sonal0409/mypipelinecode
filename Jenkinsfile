pipeline{
    agent any // here any means that pipeline can run on any available agent or VM. 
    //  - current VM is our agent right now where pipeline can execute
    tools{
        maven 'mymaven' 
        // here we are giving the name of maven tool which is already configured in jenkins global tool configuration
    }
    stages{
        stage('Checkout the code from git'){
            steps{
               git 'https://github.com/Sonal0409/DevOpsCodeDemo.git'
               
            }
        }
        stage('Compile the code'){
            steps{
                sh 'mvn compile'
                
            }
        }
         stage('Review the code'){
            steps{
                sh 'mvn pmd:pmd'
                
            }
        }
        stage('Test the code'){
            steps{
                sh 'mvn test'
                
            }
        }
        stage('Package the code'){
            steps{
                sh 'mvn package'
                
            }
        }

    }
    
}










