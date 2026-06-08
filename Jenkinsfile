pipeline {
    agent any
    
    tools {
        maven 'Maven 3.9.16'  // 使用 Jenkins 配置的 Maven
        jdk 'JDK 21'          // 使用 Jenkins 配置的 JDK
    }
    
    stages {
        stage('Checkout') {
            steps {
                echo 'Cloning repository...'
                git branch: 'main', 
                    url: 'https://github.com/kaminaritukane/jenkins_demo.git'
            }
        }
        
        stage('Build') {
            steps {
                echo 'Building application...'
                // 直接使用 Jenkins 的 mvn 命令，不用 ./mvnw
                sh 'mvn clean package -DskipTests'
            }
            post {
                success {
                    echo 'Build completed successfully!'
                    archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
                }
                failure {
                    echo '❌ Build failed!'
                }
            }
        }
        
        stage('Test') {
            steps {
                echo 'Running tests...'
                // 同样使用 mvn 命令运行测试
                sh 'mvn test'
            }
            post {
                success {
                    echo 'All tests passed!'
                    junit 'target/surefire-reports/*.xml'  // 发布测试报告
                }
                failure {
                    echo 'Some tests failed!'
                }
            }
        }
    }
    
    post {
        always {
            echo 'Pipeline execution completed.'
            cleanWs()  // 清理工作空间（可选）
        }
        success {
            echo '🎉 Pipeline completed successfully!'
        }
        failure {
            echo '💥 Pipeline failed! Check the logs for details.'
        }
    }
}