pipeline {
    agent any

    stages {
        stage('Check tools') {
            steps {
                sh '''
                  set -eu
                  kubectl version --client
                '''
            }
        }

        stage('Deploy success-web to dev') {
            steps {
                withCredentials([
                    file(credentialsId: 'kubeconfig-dev', variable: 'KUBECONFIG')
                ]) {
                    sh '''
                      set -eu

                      kubectl apply -f k8s/dev/success-web.yaml

                      kubectl rollout status deployment/success-web \
                        --namespace dev \
                        --timeout=180s

                      kubectl get deployment,pods,service \
                        --namespace dev \
                        -l app=success-web
                    '''
                }
            }
        }
    }
}
