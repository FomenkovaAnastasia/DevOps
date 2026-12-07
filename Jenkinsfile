pipeline {
    agent any
    stages {
        stage('Подготовка окружения') {
            steps {
                echo 'Установка зависимостей и клонирование...'
                dir('ansible') {
                    ansiblePlaybook(
                        installation: 'ansible',
                        playbook: 'site.yml',
                        inventory: 'inventory/prod/hosts',
                        tags: 'deploy',
                        colorized: true
                    )
                }
            }
        }
        stage('Запуск приложений') {
            steps {
                echo 'Запуск контейнеров через Docker Compose...'
                dir('ansible') {
                    ansiblePlaybook(
                        installation: 'ansible',
                        playbook: 'site.yml',
                        inventory: 'inventory/prod/hosts',
                        tags: 'up',
                        colorized: true
                    )
                }
            }
        }
    }
}
