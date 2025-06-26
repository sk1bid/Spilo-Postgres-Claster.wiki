## Развертывание и масштабирование PostgreSQL кластера с Spilo/Patroni и Docker

### Введение
Данная страница описывает процесс развертывания и масштабирования высокодоступного кластера PostgreSQL с использованием Spilo (Docker-образ от Zalando, содержащий PostgreSQL и Patroni) и Patroni (система для управления высокой доступностью PostgreSQL). В качестве распределенного хранилища конфигурации используется etcd. Все компоненты оркестрируются с помощью Docker Compose.

### Необходимые компоненты

Docker и Docker Compose

Docker-образ Spilo (https://github.com/zalando/spilo.git)

etcd (будет развернут через Docker Compose)

Клиент PostgreSQL (psql)

### Конфигурация Docker Compose
Для развертывания кластера используется файл docker-compose.yml. В нем определены сервисы для etcd-кластера (3 узла) и Spilo/Patroni узлов.


### Развертывание кластера

#### 1. Запуск кластера в режиме одного узла
Для первоначального развертывания, демонстрирующего запуск одиночного экземпляра PostgreSQL, запускаются etcd-сервисы и только один Spilo-сервис.

`docker compose -f docker-compose.yml up -d`

![1](https://github.com/user-attachments/assets/54315f70-5b75-42d6-bcc1-e42b81f12f99)


#### 2. Проверка статуса одиночного узла
Для проверки статуса Patroni-кластера и роли запущенного узла используется команда patronictl list внутри контейнера Spilo.

`docker exec patroni-spilo-1 patronictl list`

![2](https://github.com/user-attachments/assets/a1d8a748-4433-474e-953b-af5c7a7c2771)


#### 3. Подключение к PostgreSQL
Подключение к запущенному PostgreSQL-серверу осуществляется через psql. Для моей конфигурации введите пароль: is342

`psql -h localhost -p _порт_узла_spilo -U postgres -d postgres`

![image](https://github.com/user-attachments/assets/65b5d1d2-8696-4411-a2b3-ceab8bd59661)


#### 4. Масштабирование кластера до трех узлов
Для масштабирования кластера до трех узлов, необходимо запустить полный docker-compose. Запустится 3 etcd и spilo сервиса.

`docker compose up -d`

![3](https://github.com/user-attachments/assets/1348f11e-b025-407b-ae30-d3111335ec0b)

##### После запуска необходимо немного подождать (1-2 мин) для полной инициализации leader и replica узлов

#### 5. Проверка статуса кластера из трех узлов ===
После успешного запуска всех узлов, Patroni автоматически организует репликацию. Один узел станет Leader (Primary), а остальные — Replica.

`docker exec spilo1 patronictl list`

![4](https://github.com/user-attachments/assets/b70c960c-ea21-44f2-b3ca-1682eeea695d)


#### 6. Проверка репликации
Для проверки того, что узлы действительно являются репликами, можно подключиться к ним и выполнить SQL-запрос SELECT pg_is_in_recovery();.

`psql -h localhost -p _порт_узла_spilo_ -U postgres`

![image](https://github.com/user-attachments/assets/4cda1026-9430-4448-a343-3fcad54695a6)

##### Результат t (true) подтверждает, что данный узел является репликой и находится в режиме восстановления (т.е. получает изменения от primary).

#### 7. Тестирование отказа
Для демонстрации высокой доступности можно имитировать отказ primary-узла и наблюдать за автоматическим переключением Patroni на новый primary.

Предположим, spilo1 является лидером:

`docker stop spilo1`

Затем проверяем статус на оставшихся узлах:

`docker exec spilo2 patronictl list`

![image](https://github.com/user-attachments/assets/8fb14796-4d91-4428-864b-1223a845f759)

После остановки бывшего лидера и проверки patronictl list на одном из оставшихся узлов, один из них должен будет стать Leader. Например, если spilo1 был остановлен, то spilo3 мог стать Leader:

docker start spilo1

![image](https://github.com/user-attachments/assets/319509c9-216b-48c5-8647-230b9c101aa0)

После перезапуска spilo1, он присоединяется к кластеру как Replica, а spilo3 остается Leader, демонстрируя успешное восстановление кластера после отказа.

### Выводы
Проведенная работа подтверждает эффективность использования Spilo и Patroni в связке с Docker Compose для развертывания и управления высокодоступными PostgreSQL-кластерами. Система Patroni успешно справляется с автоматическим выбором primary-узла, репликацией и обеспечением непрерывной работы базы данных даже при отказе отдельных компонентов.