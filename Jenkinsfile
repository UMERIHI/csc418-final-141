pipeline {
    agent any

    triggers {
        pollSCM('H/2 * * * *')
    }

    environment {
        IMAGE_NAME = 'shopcalc-141'
        CONTAINER_NAME = 'shopcalc-141'
        HOST_PORT = '8141'
        REG_NO = 'FA23-BSE-141'
        JAVA_HOME = '/usr/lib/jvm/java-17-amazon-corretto.x86_64'
    }

    stages {
        stage('Build') {
            steps {
                sh 'mvn -B -DskipTests compile'
            }
        }

        stage('Test') {
            steps {
                sh 'mvn -B test'
            }
            post {
                always {
                    junit 'target/surefire-reports/*.xml'
                }
            }
        }

        stage('Package') {
            steps {
                sh 'mvn -B -DskipTests package'
                archiveArtifacts artifacts: 'target/shopcalc.jar', fingerprint: true
            }
        }

        stage('Docker image') {
            steps {
                sh 'docker build -t ${IMAGE_NAME}:${BUILD_NUMBER} -t ${IMAGE_NAME}:latest .'
            }
        }

        stage('Approve') {
            steps {
                timeout(time: 10, unit: 'MINUTES') {
                    input message: "Deploy ${CONTAINER_NAME} build ${BUILD_NUMBER} to port ${HOST_PORT}?", ok: 'Deploy'
                }
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    docker rm -f ${CONTAINER_NAME} || true
                    docker run -d --name ${CONTAINER_NAME} \
                      -e REG_NO=${REG_NO} \
                      -p ${HOST_PORT}:8080 \
                      ${IMAGE_NAME}:${BUILD_NUMBER}
                '''
            }
        }

        stage('Smoke test') {
            steps {
                sh '''
                    set -e
                    sleep 3
                    check() {
                      input="$1"
                      expected="$2"
                      actual=$(curl -fsS "http://127.0.0.1:${HOST_PORT}/score?x=${input}" | tr -d "[:space:]")
                      echo "score(${input})=${actual}, expected ${expected}"
                      test "${actual}" = "${expected}"
                    }
                    check 5 51
                    check 2 27
                '''
            }
        }
    }

    post {
        success {
            echo "SUCCESS: ${CONTAINER_NAME} build ${BUILD_NUMBER} is running on port ${HOST_PORT}."
        }
        failure {
            echo "FAILURE: pipeline stopped. The previously running container was left unchanged unless Deploy had already started."
        }
        always {
            sh 'docker image prune -f || true'
        }
    }
}
