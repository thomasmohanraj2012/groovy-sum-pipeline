pipeline {
    agent any

    parameters {
        string(name: 'NUM1', defaultValue: '0', description: 'First number')
        string(name: 'NUM2', defaultValue: '0', description: 'Second number')
        string(name: 'NUM3', defaultValue: '0', description: 'Third number')
    }

    stages {
        stage('Calculate Sum') {
            steps {
                script {
                    // Convert parameters to integers
                    def n1 = NUM1.toInteger()
                    def n2 = NUM2.toInteger()
                    def n3 = NUM3.toInteger()

                    def sum = n1 + n2 + n3
                    echo "The sum of ${n1}, ${n2}, and ${n3} is: ${sum}"
                }
            }
        }
    }

    post {
        success {
            echo "Pipeline executed successfully!"
        }
        failure {
            echo "Pipeline failed!"
        }
    }
}
