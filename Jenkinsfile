pipeline {
    agent any

    environment {
        SONAR_SERVER = 'SonarQubeServer'
    }

    stages {
        stage('1. Checkout') {
            steps {
                checkout scm
            }
            post {
                failure {
                    echo 'GAGAL di stage Checkout: periksa akses/branch repository GitHub.'
                }
            }
        }

        stage('2. Build') {
            steps {
                sh 'npm ci'
            }
            post {
                failure {
                    echo 'GAGAL di stage Build: periksa package.json dan package-lock.json.'
                }
            }
        }

        stage('3. Unit Test') {
            steps {
                // Pastikan di package.json ada Jest / script coverage yang menghasilkan coverage/lcov.info
                sh 'npm test -- --coverage --coverageThreshold="{\\"global\\":{\\"lines\\":70}}"'
            }
            post {
                failure {
                    echo 'GAGAL di stage Unit Test: ada test gagal atau code coverage < 70%.'
                }
            }
        }

        stage('4. SAST via SonarQube') {
            steps {
                withSonarQubeEnv("${SONAR_SERVER}") {
                    sh 'sonar-scanner'
                }
                timeout(time: 5, unit: 'MINUTES') {
                    // Gagal otomatis jika Quality Gate tidak PASSED
                    waitForQualityGate abortPipeline: true
                }
            }
            post {
                failure {
                    echo 'GAGAL di stage SAST via SonarQube: Quality Gate tidak lulus!'
                }
            }
        }

        stage('5. Archive Artifact') {
            steps {
                archiveArtifacts artifacts: 'package.json,package-lock.json,coverage/lcov.info', fingerprint: true
            }
            post {
                failure {
                    echo 'GAGAL di stage Archive Artifact.'
                }
            }
        }
    }

    post {
        success {
            echo 'Pipeline CI BERHASIL seluruhnya!'
        }
        failure {
            echo 'Pipeline CI GAGAL! Silakan cek log stage di atas.'
        }
    }
}