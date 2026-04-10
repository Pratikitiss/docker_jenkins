pipeline {
   agent any

   environment {
	DOCKER_IMAGE = 'hello-world-python:latest'
   	}

	stages {
	stage('Checkout') {
		steps {
			git branch: 'main', url:
			'https://github.com/Pratikitiss/docker_jenkins.git'
			}
		}


		stage('Docker Build') {
		steps {
      		script {
			if (fileExists('Dockerfile')) {
				sh "docker build -t
				${env.DOCKER_IMAGE} ."
			} else {
   				error "Dockerfile not found in the workspace .Please crete one for your Python appliacation."
			}
		}
	}
}

	stage('Docker Run (Optional)') {
	steps {
		sh "docker run --rm ${env.DOCKER_IMAGE}"
	}

	}
	}
	post {
         	success  { echo 'Suceess'	}
	        failure { echo 'Failure '}
    }   }			

				
