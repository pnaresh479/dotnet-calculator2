pipeline {
    agent { label 'built-in' }  // Force the pipeline to run on the master node

    environment {
        SONARQUBE_SERVER = 'sonarcloud'
        PROJECT_KEY      = 'dotnet-calculator2'
        ORGANIZATION     = 'pnaresh479'
        BUILD_CONFIG     = 'Release'
        APP_PATH         = 'CalculatorApp'
        INSTALLER_PATH   = 'Installer'
        OUTPUT_DIR       = 'output'
        WIX_PATH         = "C:/users/admin/.dotnet/tools"
        DOTNET           = "C:/Program Files/dotnet/sdk"
        JAVA_HOME        = "C:/DevTools/java/openjdk21/jdk-21.0.2"
        CODE_SIGN_CERT   = "C://code-sign-certificates"  
        SIGN_TOOL_PATH   = "C://Program Files (x86)//Windows Kits//10//bin//10.0.19041.0//x64"
    }

    stages {
        stage('Checkout Code') {
            steps {
                echo 'Checking out code from GitHub...'
                git branch: 'main', url: 'https://github.com/pnaresh479/dotnet-calculator2.git'
            }
        }

        stage('Restore Dependencies') {
            steps {
                echo '🔧 Restoring .NET dependencies...'
                dir("${APP_PATH}") {
                    bat "dotnet restore"
                }
            }
        }

        stage('Build Application') {
            steps {
                echo 'Building the .NET project...'
                dir("${APP_PATH}") {
                    bat "dotnet build --configuration ${BUILD_CONFIG}"
                }
            }
        }

        stage('Publish Application') {
            steps {
                echo 'Publishing application for installer...'
                dir("${APP_PATH}") {
                    bat "dotnet publish -c ${BUILD_CONFIG} -r win-x64 --self-contained true"
                }
            }
        }

        stage('SonarQube Analysis') {
            steps {
                echo '🔍 Starting SonarCloud analysis...'
                echo "📁 Application path: ${APP_PATH}"

                // Securely bind SonarCloud token
                withCredentials([string(credentialsId: 'sonarcloud-token', variable: 'SONAR_TOKEN')]) {
                    withSonarQubeEnv("${SONARQUBE_SERVER}") {
                        dir("${APP_PATH}") {
                            withEnv(["PATH=${env.PATH};${env.JAVAHOME}"]) {
                                echo 'Preparing to run SonarCloud analysis...'
                                // Ensure local tool manifest is used
                                bat 'dotnet tool restore'

                                // Diagnostic: Check dotnet and tool availability
                                bat 'dotnet --info'
                                bat 'dotnet tool list'

                                // Begin SonarCloud analysis using local tool
                                bat 'dotnet tool run dotnet-sonarscanner begin /k:"' + PROJECT_KEY + '" /o:"' + ORGANIZATION + '" /d:sonar.host.url=https://sonarcloud.io /d:sonar.login=' + SONAR_TOKEN + '"/d:sonar.scanner.javaExePath=' + env.JAVA_HOME + '/bin/java.exe"'

                                // Build the project
                                bat "dotnet build --configuration ${BUILD_CONFIG}"

                                // End SonarCloud analysis
                                bat 'dotnet tool run dotnet-sonarscanner end /d:sonar.login=' + SONAR_TOKEN
                            }
                        }
                    }
                }
            }
        }

        stage('Build Installer (WiX)') {
            steps {
                echo 'Building installer using WiX...'
                dir("${INSTALLER_PATH}") {
                    withEnv(["PATH=${env.PATH};${env.WIX_PATH}"]) {
                        bat """
                            wix build CalculatorApp.wxs -o CalculatorApp.msi 
                        """
                    }
                }
            }
        }

        stage('sign Installer') {
            steps {
                withCredentials([string(credentialsId: 'codesign-password', variable: 'CODE_SIGN_PASSWORD')]) {
                    echo 'Signing the installer...'
                    dir("${INSTALLER_PATH}") {
                        withEnv(["PATH=${env.PATH};${env.SIGN_TOOL_PATH}"]) {
                            // Replace with your actual signing command and parameters
                            bat """
                                signtool sign  /f "${env.CODE_SIGN_CERT}/my_cert.pfx" /p "${CODE_SIGN_PASSWORD}" /tr http://timestamp.digicert.com /td sha256 /fd sha256 CalculatorApp.msi
                            """
                        }
                    }
                }
            }
        }

        stage('codesign verification') {
            steps {
                echo 'Verifying the code signature...'
                dir("${INSTALLER_PATH}") {
                    withEnv(["PATH=${env.PATH};${env.SIGN_TOOL_PATH}"]) {
                        bat """
                            signtool verify /pa /v CalculatorApp.msi
                        """
                    }
                }
            }
        }

        stage('Archive Artifacts') {
            steps {
                echo 'Archiving installer output...'
                dir("${INSTALLER_PATH}") {
                    archiveArtifacts artifacts: 'CalculatorApp.msi', fingerprint: true
                }
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
        }
        failure {
            echo 'Pipeline failed!'
        }
    }
}
