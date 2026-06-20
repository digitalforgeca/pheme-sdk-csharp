// Pheme SDK for C# — Jenkins CI Pipeline
// Copyright 2026 Digital Forge Studios Inc.

pipeline {
    agent any

    environment {
        DOTNET_CLI_TELEMETRY_OPTOUT = '1'
        DOTNET_NOLOGO               = '1'
    }

    stages {
        stage('Restore') {
            steps {
                sh 'dotnet restore PhemeSdk.slnx'
            }
        }

        stage('Build') {
            steps {
                sh 'dotnet build PhemeSdk.slnx --configuration Release --no-restore'
            }
        }

        stage('Test') {
            steps {
                sh '''
                    dotnet test PhemeSdk.slnx \
                        --configuration Release \
                        --no-build \
                        --logger "trx;LogFileName=results.trx" \
                        --collect:"XPlat Code Coverage"
                '''
            }
            post {
                always {
                    junit 'tests/**/TestResults/*.trx'
                }
            }
        }

        stage('Pack (dry run)') {
            when { branch 'main' }
            steps {
                sh '''
                    dotnet pack src/Pheme.Sdk/Pheme.Sdk.csproj \
                        --configuration Release \
                        --no-build \
                        --output ./nupkg
                '''
                archiveArtifacts artifacts: 'nupkg/*.nupkg', fingerprint: true
            }
        }
    }

    post {
        always {
            cleanWs()
        }
    }
}
