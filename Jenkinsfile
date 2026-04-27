pipeline {
    agent any

    stages {

        stage('Fetch Environment Variables') {
            steps {
                script {
                    env.REPO_URL = sh(
                        script: "grep REPO_URL /home/ubuntu/secrets/.operation-ui | cut -d= -f2 | tr -d '\\r'",
                        returnStdout: true
                    ).trim()

                    env.BRANCH_NAME = sh(
                        script: "grep BRANCH_NAME /home/ubuntu/secrets/.operation-ui | cut -d= -f2 | tr -d '\\r'",
                        returnStdout: true
                    ).trim()

                    env.REPO_DIR = sh(
                        script: "grep REPO_DIR /home/ubuntu/secrets/.operation-ui | cut -d= -f2 | tr -d '\\r'",
                        returnStdout: true
                    ).trim()
                }
            }
        }

        stage('Prepare Repository') {
            steps {
                sh """
                    if [ -d "$REPO_DIR" ]; then
                        chmod -R 755 $REPO_DIR
                    fi
                """
            }
        }

        stage('Pull Latest Changes') {
            steps {
                sh """
                    if [ ! -d "$REPO_DIR/.git" ]; then
                        git clone $REPO_URL -b $BRANCH_NAME $REPO_DIR
                    else
                        cd $REPO_DIR && git reset --hard HEAD && git pull origin $BRANCH_NAME
                    fi
                """
            }
        }

        stage('Install Dependencies') {
            steps {
                sh """
                    cd $REPO_DIR && npm install
                """
            }
        }

        stage('Run Next.js App') {
            steps {
                sh """
                    cd $REPO_DIR && npm run build
                    pm2 delete operation-ui || true
                    PORT=3020 pm2 start npm --name "operation-ui" -- start
                    pm2 save
                """
            }
        }
    }

     post {
        success {
            echo 'Next.js application deployed successfully!'
        }


        failure {
            echo 'Deployment failed.'
            emailext(
                subject: "FAILED: Job '${env.JOB_NAME} [${env.BUILD_NUMBER}]'",
                body: """
                    <html>
                        <head>
                            <style>
                                body { font-family: Arial, sans-serif; color: #333; line-height: 1.6; }
                                h2 { color: #e74c3c; }
                                .details { margin-top: 20px; }
                                .label { font-weight: bold; }
                                .link { color: #3498db; text-decoration: none; }
                                .footer { margin-top: 30px; font-size: 0.9em; color: #7f8c8d; }
                            </style>
                        </head>
                        <body>
                            <h2>Build Failed</h2>
                            <p>The Jenkins job has failed. Please review the details below:</p>
                            <div class="details">
                                <p><span class="label">Job:</span> ${env.JOB_NAME}</p>
                                <p><span class="label">Build Number:</span> ${env.BUILD_NUMBER}</p>
                                <p><span class="label">Console Output:</span> <a href="${env.BUILD_URL}console" class="link">View the console output</a></p>
                            </div>
                        </body>
                    </html>
                """,
                from: 'selamnew@ienetworksolutions.com',
                recipientProviders: [[$class: 'DevelopersRecipientProvider']],
                to: 'yonas.t@ienetworks.co, surafel@ienetworks.co, abeselom.g@ienetworksolutions.com, yohannes.t@ienetworks.co'
            )
        }
    }
}
