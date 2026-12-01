
pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
        timestamps()
    }

    stages {

        // STAGE 1: Checkout source code
        stage('Checkout Code') {
            steps {
                echo 'Checking out source code from GitHub'
                checkout scm
            }
        }

        // STAGE 2: Check Python
        stage('Check Python') {
            steps {
                sh 'python3 --version'
            }
        }

        // STAGE 3: Install dependencies
        stage('Install Dependencies') {
            steps {
                dir('Project') {
                    sh '''
                        set -eu

                        python3 -m venv .venv
                        .venv/bin/pip install -r requirements.txt
                    '''
                }
            }
        }

        // STAGE 4: Validate Python application
        stage('Validate Application') {
            steps {
                dir('Project') {
                    sh '''
                        set -eu

                        .venv/bin/python -m py_compile app.py

                        echo "Application validation successful"
                    '''
                }
            }
        }

        // STAGE 5: Run automated tests if available
        stage('Run Automated Tests') {
            steps {
                dir('Project') {
                    sh '''
                        set -eu

                        if [ -f test_app.py ]; then
                            echo "Running automated tests..."

                            .venv/bin/python -m unittest test_app
                        else
                            echo "WARNING: test_app.py not found."
                            echo "Automated tests skipped."
                        fi
                    '''
                }
            }
        }

        // STAGE 6: Deploy application to Ubuntu EC2
        stage('Deploy to EC2') {
            steps {
                withCredentials([
                    sshUserPrivateKey(
                        credentialsId: 'bugtracker-ec2-ssh',
                        keyFileVariable: 'SSH_KEY',
                        usernameVariable: 'SSH_USER'
                    )
                ]) {

                    sh '''
                        set -eu

                        echo "Creating application release..."

                        tar -czf bugtracker-release.tar.gz \
                            -C Project \
                            app.py requirements.txt templates

                        echo "Copying release to Ubuntu EC2..."

                        scp -i "$SSH_KEY" \
                            -o BatchMode=yes \
                            -o StrictHostKeyChecking=accept-new \
                            bugtracker-release.tar.gz \
                            "$SSH_USER@10.0.1.13:/tmp/bugtracker-release.tar.gz"

                        echo "Connecting to application EC2..."

                        ssh -i "$SSH_KEY" \
                            -o BatchMode=yes \
                            -o StrictHostKeyChecking=accept-new \
                            "$SSH_USER@10.0.1.13" 'set -eu

                            APP_DIR=/home/ubuntu/e-bugtracker/Project

                            RELEASE_DIR=$(mktemp -d /tmp/bugtracker-release.XXXXXX)

                            cleanup() {
                                rm -rf "$RELEASE_DIR"
                                rm -f /tmp/bugtracker-release.tar.gz
                            }

                            trap cleanup EXIT

                            echo "Checking application directory..."

                            if [ ! -d "$APP_DIR" ]; then
                                echo "ERROR: Application directory not found"
                                exit 1
                            fi

                            if [ ! -x "$APP_DIR/.venv/bin/pip" ]; then
                                echo "ERROR: Python virtual environment not found"
                                exit 1
                            fi

                            echo "Extracting application release..."

                            tar -xzf /tmp/bugtracker-release.tar.gz \
                                -C "$RELEASE_DIR"

                            echo "Updating application files..."

                            cp "$RELEASE_DIR/app.py" "$APP_DIR/app.py"

                            cp "$RELEASE_DIR/requirements.txt" \
                                "$APP_DIR/requirements.txt"

                            cp -a "$RELEASE_DIR/templates/." \
                                "$APP_DIR/templates/"

                            echo "Installing application dependencies..."

                            "$APP_DIR/.venv/bin/pip" install \
                                -r "$APP_DIR/requirements.txt"

                            echo "Restarting Bugtracker service..."

                            sudo systemctl restart bugtracker

                            sudo systemctl is-active --quiet bugtracker

                            echo "Checking application health..."

                            for i in $(seq 1 12); do

                                if curl -fsS \
                                    http://127.0.0.1:5000/ >/dev/null; then

                                    echo "Application health check passed"
                                    break
                                fi

                                if [ "$i" -eq 12 ]; then

                                    echo "Application health check failed"

                                    sudo journalctl \
                                        -u bugtracker \
                                        -n 50 \
                                        --no-pager

                                    exit 1
                                fi

                                sleep 5
                            done

                            echo "Deployment successful"
                            '
                    '''

                    sh 'rm -f bugtracker-release.tar.gz'
                }
            }
        }
    }

    // PIPELINE RESULT
    post {

        success {
            echo 'CI/CD pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check Console Output for details.'
        }

        always {
            echo 'Pipeline execution finished.'
        }
    }
}
