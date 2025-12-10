# Лабораторная работа №3. Облачные сети (AWS VPC)

Вариант: k23

## 1. Описание лабораторной работы

В этой лабораторной работе я вручную развёрнул архитектуру виртуальной сети в AWS, включающую:

* VPC с заданным адресным пространством;
* публичную подсеть для веб-сервера и bastion-host;
* приватную подсеть для базы данных;
* Internet Gateway для публичного трафика;
* NAT Gateway для выхода приватной подсети в интернет;
* две таблицы маршрутов (public / private);
* три Security Groups;
* три EC2-инстанса:

  * web-server,
  * bastion-host,
  * db-server.

После создания инфраструктуры я проверил её работоспособность: открыл веб-страницу, подключился через bastion-host по SSH, протестировал доступ к базе данных, проверил работу NAT Gateway и корректно удалил ресурсы.

## 2. Постановка задачи

Мне требовалось:

1. Создать собственную VPC с CIDR 10.(k%30).0.0/16.
2. Настроить публичную и приватную подсети.
3. Создать Internet Gateway и NAT Gateway.
4. Настроить две таблицы маршрутов.
5. Создать Security Groups для разных типов инстансов.
6. Развернуть три EC2-инстанса с правильными user-data-скриптами.
7. Проверить доступность web-сервера, работу SSH через bastion-host и работу NAT.
8. В дополнительной части — осуществить SSH-подключение в приватную подсеть через -A и -J.
9. Корректно удалить ресурсы.


## 3. Цель и основные этапы работы

Цель работы — освоить создание изолированной сетевой инфраструктуры в AWS и понять, как взаимодействуют публичные и приватные ресурсы.

Основные этапы:

* создание VPC и подсетей;
* настройка IGW, NAT Gateway;
* создание и привязка Route Tables;
* настройка Security Groups;
* развёртывание EC2-инстансов;
* проверка связности;
* удаление ресурсов.


## 4. Практическая часть

### Шаг 1. Подготовка среды

1. Вошёл в AWS Console.
2. Выбрал регион Frankfurt (eu-central-1).
3. Открыл сервис VPC.


### Шаг 2. Создание VPC

Создал VPC:

* Name: student-vpc-k23
* CIDR: 10.23.0.0/16
* Tenancy: Default

<img width="1280" height="765" alt="image" src="https://github.com/user-attachments/assets/58aef986-54ef-4ae9-ae96-dea54066df48" />

### Шаг 3. Создание Internet Gateway

1. Создал IGW: student-igw-k23.
2. Выполнил Attach to VPC → student-vpc-k23.

<img width="1280" height="1045" alt="image" src="https://github.com/user-attachments/assets/0b0a8dd6-3086-4f78-ab31-11a6a7442104" />

### Шаг 4. Создание подсетей

#### Публичная подсеть:

* Name: public-subnet-k23
* CIDR: 10.23.1.0/24
* AZ: eu-central-1a

<img width="1280" height="1007" alt="image" src="https://github.com/user-attachments/assets/7da1a65a-042c-4108-acff-f24c7084fd51" />

#### Приватная подсеть:

* Name: private-subnet-k23
* CIDR: 10.23.2.0/24
* AZ: eu-central-1b

<img width="1280" height="1151" alt="image" src="https://github.com/user-attachments/assets/b3ec4ac7-a3f3-4eb1-a7aa-d5be4a8147a4" />

### Шаг 5. Таблицы маршрутов

#### Публичная таблица

* Name: public-rt-k23
* Route: 0.0.0.0/0 → Internet Gateway

Затем привязал её к public-subnet-k23.

<img width="1280" height="816" alt="image" src="https://github.com/user-attachments/assets/e24f4a66-1603-4127-988f-5701031c7834" />
<img width="1280" height="1107" alt="image" src="https://github.com/user-attachments/assets/0d6e5872-aaf0-4689-a997-0ac8a503b0fe" />

#### Приватная таблица

* Name: private-rt-k23
* Привязал к private-subnet-k23.

<img width="1280" height="404" alt="image" src="https://github.com/user-attachments/assets/c61e7d36-8732-4fbe-85d7-9c2cb6a62f22" />

### Шаг 6. NAT Gateway

#### 6.1. Elastic IP

Выделил новый Elastic IP.

<img width="1280" height="566" alt="image" src="https://github.com/user-attachments/assets/478fe73f-ec3f-4f74-b1ac-e3bfc5e47bb0" />


#### 6.2. NAT Gateway

Создал NAT в:

* public-subnet-k23
* присвоил выделенный EIP

#### 6.3. Добавил маршрут в private-rt

* 0.0.0.0/0 → nat-gateway-k23

### Шаг 7. Security Groups

#### web-sg-k23:

* HTTP 80 → 0.0.0.0/0
* HTTPS 443 → 0.0.0.0/0


#### bastion-sg-k23:

* SSH 22 → My IP (/32)


#### db-sg-k23:

* MySQL 3306 → web-sg-k23
* MySQL 3306 → bastion-sg-k23
* SSH 22 → bastion-sg-k23

### Шаг 8. Создание EC2-инстансов
AMI: Amazon Linux 2
Instance type: t3.micro
Key pair: student-key-k23.pem


#### 8.1 Web-server (публичная подсеть)

User data:

#!/bin/bash
dnf install -y httpd php
echo "<?php phpinfo(); ?>" > /var/www/html/index.php
systemctl enable httpd
systemctl start httpd

а<img width="1280" height="923" alt="image" src="https://github.com/user-attachments/assets/911d8b3d-a40d-4d75-a487-51d6fb8c1e03" />


#### 8.2 DB-server (приватная подсеть)

User data:

#!/bin/bash
dnf install -y mariadb105-server
systemctl enable mariadb
systemctl start mariadb
mysql -e "ALTER USER 'root'@'localhost' IDENTIFIED BY 'StrongPassword123!'; FLUSH PRIVILEGES;"

<img width="1280" height="944" alt="image" src="https://github.com/user-attachments/assets/de8f8f26-3606-4ec5-af90-c07e3154e8b8" />


#### 8.3 Bastion-host (публичная подсеть)

User data:

#!/bin/bash
dnf install -y mariadb105

<img width="1243" height="901" alt="image" src="https://github.com/user-attachments/assets/146c751b-4ec2-4d9d-a7b2-c9517678e39e" />


### Шаг 9. Проверка работы

#### 9.1 Проверка web-сервера

Открыл в браузере:

http://<web-public-ip>

Увидел phpinfo().

<img width="1228" height="1280" alt="image" src="https://github.com/user-attachments/assets/72ba5724-3a90-4152-9079-1deb3b66277f" />

#### 9.2 SSH на bastion-host

ssh -i student-key-k23.pem ec2-user@<bastion-public-ip>

<img width="1280" height="494" alt="image" src="https://github.com/user-attachments/assets/1cbcb2d4-ecd9-40b7-a038-8d926b511524" />

#### 9.3 Проверка интернета на bastion-host

ping -c 4 google.com


#### 9.4 Подключение к базе данных

mysql -h <db-private-ip> -u root -p

### Шаг 10. Доп. задание: SSH через bastion (-A, -J)

Локально:

eval "$(ssh-agent -s)"
ssh-add student-key-k23.pem

Подключение через bastion:

ssh -A -J ec2-user@<bastion-ip> ec2-user@<db-private-ip>

* -A — проброс SSH-агента;
* -J — jump host.

Установка и обновление:

sudo dnf update -y
sudo dnf install -y htop

### Шаг 11. Удаление ресурсов

Удалил в порядке:

1. EC2 инстансы
2. NAT Gateway
3. Elastic IP
4. Security Groups
5. Internet Gateway (Detach + Delete)
6. Route Tables
7. Subnets
8. VPC

## 5. Ответы на контрольные вопросы

### 1. Что означает маска /16?

Она выделяет 16 бит под адрес сети и 16 — под хосты. Это удобный диапазон для разбиения на подсети /24.

### 2. Является ли подсеть публичной сразу?

Нет. Она станет публичной только после добавления маршрута через IGW.

### 3. Является ли подсеть приватной сразу?

Нет. Она становится приватной, когда у неё нет маршрута на IGW и нет публичных IP.

### 4. Зачем привязывать таблицу маршрутов к подсети?

Чтобы подсеть использовала именно эту таблицу, а не main route table.

### 5. Как работает NAT Gateway?

Он заменяет приватные IP инстансов на свой публичный, позволяя исходящие соединения, но блокируя входящие.

### 6. Что такое Bastion Host?

Это точка входа в приватную подсеть, через которую выполняется SSH доступ к приватным инстансам.

### 7. Что делают опции -A и -J?

* -A — пробрасывает SSH-агент.
* -J — задаёт jump-host (маршрутизацию подключения через bastion).


## 6. Список источников

1. AWS Documentation (VPC, EC2, NAT Gateway)
2. Материалы преподавателя
3. man ssh / Linux docs


## 7. Вывод

Я успешно развернул сетевую архитектуру в AWS, настроил взаимодействие публичных и приватных ресурсов, проверил работу всех компонентов и научился:

* проектировать VPC с несколькими подсетями;
* настраивать маршрутизацию и изоляцию;
* использовать NAT Gateway и IGW;
* управлять доступом через Security Groups;
* подключаться в приватную сеть через bastion-host;
* корректно удалять облачную инфраструктуру.

