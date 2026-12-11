@Library('existing-build-control')
@Library('corda-shared-build-pipeline-steps@5.3')
import static com.r3.build.BuildControl.killAllExistingBuildsForJob

killAllExistingBuildsForJob(env.JOB_NAME, env.BUILD_NUMBER.toInteger())

pipeline {
    agent {
        dockerfile {
            filename '.ci/Dockerfile'
            additionalBuildArgs "--build-arg USER=stresstester"
            // /host_tmp: the build machine's /tmp, read-only. Used by the Snyk Security stage to reach the Snyk CLI.
            args '-v /var/run/docker.sock:/var/run/docker.sock --group-add 999 -v /tmp:/host_tmp:ro'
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
                // The Snyk plugin (used by snykCordaScan) downloads the Snyk CLI into /tmp/snyk on the build machine,
                // but runs it from /tmp/snyk inside this container, where it does not exist.
                // We do not mount /tmp/snyk directly: if that folder is missing on the build machine, Docker creates
                // it as root when the container starts, and Jenkins then gets "access denied" installing the CLI.
                // Instead, /host_tmp (the build machine's /tmp, see the agent args above) always exists, so Jenkins
                // creates /tmp/snyk itself, and this link lets the container find the CLI there.
                sh 'ln -sfn /host_tmp/snyk /tmp/snyk'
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