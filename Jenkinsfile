@Library('existing-build-control')
@Library('corda-shared-build-pipeline-steps@5.3')
import static com.r3.build.BuildControl.killAllExistingBuildsForJob

killAllExistingBuildsForJob(env.JOB_NAME, env.BUILD_NUMBER.toInteger())

pipeline {
    agent {
        dockerfile {
            filename '.ci/Dockerfile'
            additionalBuildArgs "--build-arg USER=stresstester"
            args '-v /var/run/docker.sock:/var/run/docker.sock --group-add 999'
        }
    }
    options { timestamps() }

    environment {
        EXECUTOR_NUMBER = "${env.EXECUTOR_NUMBER}"
        LOOPBACK_ADDRESS = "172.17.0.1"
        ARTIFACTORY_CREDENTIALS = credentials('artifactory-credentials')
        DOCKER_CREDENTIALS = credentials('docker-for-oracle-login')
        SNYK_API_KEY = "c4-ent-snyk"
    }

    stages {

        stage("Auth Docker for Oracle Images") {
            steps {
                sh '''
                    docker login --username ${DOCKER_CREDENTIALS_USR} --password ${DOCKER_CREDENTIALS_PSW}
                   '''
            }
        }

        stage('Snyk Security') {
//             TEMP: run Snyk on feature branch for testing
//             when {
//                 expression { (env.TAG_NAME =~ /^release-.*$/) || (env.BRANCH_NAME =~ /^release\/.*$/) }
//             }
            steps {
                script {
                    snykCordaScan(
                            snykTokenId: "${env.SNYK_API_KEY}",
                            monitor: true,
                            modules: [
                                    [name: 'contracts', artifact: 'cordapp'],
                                    [name: 'workflows', artifact: 'cordapp'],
                            ]
                    )
                }
            }
        }

        stage('Unit Tests') {
            steps {
                timeout(30) {
                    sh "./gradlew clean test --info"
                }
            }
        }
    }

    post {
        always {
            junit '**/build/test-results/**/*.xml'
        }
        cleanup {
            deleteDir() /* clean up our workspace */
        }
    }
}