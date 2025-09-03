# Установка k8s и minikube для обучения
## Конфигурация сервера
* Ubuntu 24.04
* CPU 4, 8 GB RAM
* immers.cloud
  * необходимо скопировать сертификат аутентификации для ssh, строка для подключения <br>
-     ssh -i <путь к сертифкату> ubuntu@<ip>

# Установка необходимых пакетов

1. Установка **docker**
- Скачиваем сертификат для установки **docker**
-     sudo apt-get update
      sudo apt-get install ca-certificates curl
      sudo install -m 0755 -d /etc/apt/keyrings
      sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
      sudo chmod a+r /etc/apt/keyrings/docker.asc
- Добавляем репозиторий с docker в источники для **apt**
-     echo \
      "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
      $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" | \
      sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
      sudo apt-get update
- Устаналвиваем последнюю версию докера и cli
-     sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
- Добавить docker в группу user
-     sudo usermod -aG docker $USER && newgrp docker
2. Установить **minikube**
-     curl -LO https://github.com/kubernetes/minikube/releases/latest/download/minikube-linux-amd64
-     sudo install minikube-linux-amd64 /usr/local/bin/minikube && rm minikube-linux-amd64
3. Установить **kubectl**
- **kubectl** — это командная строка (CLI) для управления кластерами Kubernetes. С помощью kubectl можно создавать, изменять, удалять и просматривать ресурсы кластера Kubernetes, выполнять команды внутри контейнеров, получать логи и многое другое. Он взаимодействует с API сервером Kubernetes, чтобы контролировать состояние и поведение кластера и приложений в нем.
- Скачиваем kubectl
-     curl -LO https://dl.k8s.io/release/`curl -LS https://dl.k8s.io/release/stable.txt`/bin/linux/amd64/kubectl
- Делаем файл исполняемым (для установки)
-     chmod +x ./kubectl
- Переместите бинарный файл в директорию из переменной окружения PATH
-     sudo mv ./kubectl /usr/local/bin/kubectl

# Запуск 
4. Запуск **minikube**
- minikube это образ кубера, который разворчивается на 1 сpu, используется для обучающих целей
-     minikube start

# Работа с kubectl
1. Императивно (без файла когфигурации) создаем деплоймент
-     kubectl create deployment first-deployment  --image=turezk1y/hi_kuber_l1
2. Декларативно (с файлом конфигурации)

2. Проверить состояние pod
-     kubectl get pod