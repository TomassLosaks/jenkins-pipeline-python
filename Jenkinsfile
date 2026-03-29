pipeline {
    agent any

    stages {

        stage('install-pip-deps') {
            steps {
                script {
                    installDeps()
                }
            }
        }

        stage('deploy-to-dev') {
            steps {
                script {
                    deployApp('dev', 7001)
                }
            }
        }

        stage('tests-on-dev') {
            steps {
                script {
                    runTests('dev')
                }
            }
        }

        stage('deploy-to-stg') {
            steps {
                script {
                    deployApp('stg', 7002)
                }
            }
        }

        stage('tests-on-stg') {
            steps {
                script {
                    runTests('stg')
                }
            }
        }

        stage('deploy-to-preprod') {
            steps {
                script {
                    deployApp('preprod', 7003)
                }
            }
        }

        stage('tests-on-preprod') {
            steps {
                script {
                    runTests('preprod')
                }
            }
        }

        stage('deploy-to-prod') {
            steps {
                script {
                    deployApp('prod', 7004)
                }
            }
        }

        stage('tests-on-prod') {
            steps {
                script {
                    runTests('prod')
                }
            }
        }
    }
}

def installDeps() {
    echo "Installing all required dependencies..."

    sh '''
    echo "Cloning python-greetings repo..."
    git clone https://github.com/mtararujs/python-greetings.git
    cd python-greetings

    echo "Listing files..."
    ls -la

    echo "Creating virtual environment..."
    python3 -m venv venv

    echo "Installing dependencies..."
    ./venv/bin/python -m pip install -r requirements.txt
    '''
}

def deployApp(env, port) {
    echo "Deploying app to ${env} environment on port ${port}..."

    sh """
    echo "Cloning python-greetings repo..."
    rm -rf python-greetings
    git clone https://github.com/mtararujs/python-greetings.git
    cd python-greetings

    echo "Stopping old service if exists..."
    pm2 delete greetings-app-${env} || true

    echo "Starting service with PM2..."
    pm2 start app.py --name greetings-app-${env} --interpreter python3 -- ${port}
    """
}

def runTests(env) {
    echo "Running API tests on ${env} environment..."

    sh """
    echo "Cloning test repo..."
    rm -rf course-js-api-framework
    git clone https://github.com/mtararujs/course-js-api-framework.git
    cd course-js-api-framework

    echo "Installing npm dependencies..."
    npm install

    echo "Running tests..."
    npm run greetings greetings_${env}
    """
}