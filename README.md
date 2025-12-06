# **Лабораторная работа №6**

## *Балансирование нагрузки в облаке AWS и авто-масштабирование*

---

## **1. Описание лабораторной работы**

### **1.1. Постановка задачи**

В данной работе необходимо развернуть отказоустойчивую и автоматически масштабируемую инфраструктуру в AWS, включающую:

* VPC с публичными и приватными подсетями
* EC2 web-сервер на Amazon Linux
* Application Load Balancer
* Auto Scaling Group, работающую на основе AMI
* CloudWatch monitoring и проверку масштабирования под нагрузкой

---

### **1.2. Цель работы**

Закрепить навыки работы с ключевыми сервисами AWS:

* VPC Networking
* EC2 instances
* Target Groups
* Load Balancers
* Auto Scaling
* CloudWatch

Научиться строить высокодоступные архитектуры и проверять реакцию AWS на нагрузку.

---

## **2. Практическая часть**

### **Шаг 1. Создание VPC и подсетей**

1. Создана новая VPC:

   * **VPC CIDR:** `10.0.0.0/16`
2. Созданы **2 публичные подсети**:

   * `public-subnet-1` — `10.0.1.0/24` (us-east-1a)
   * `public-subnet-2` — `10.0.2.0/24` (us-east-1b)
3. Созданы **2 приватные подсети**:

   * `private-subnet-1` — `10.0.3.0/24` (us-east-1a)
   * `private-subnet-2` — `10.0.4.0/24` (us-east-1b)
4. Создан **Internet Gateway** и прикреплён к VPC
5. Для публичных подсетей настроена Route Table:

   * `0.0.0.0/0 → Internet Gateway`

Публичные подсети теперь имеют интернет-доступ, приватные — нет.

![1](screenshots/1.jpg)
![2](screenshots/2.jpg)
![3](screenshots/3.jpg)
---

### **Шаг 2. Создание и настройка виртуальной машины**

Создан EC2-инстанс:

* **AMI:** Amazon Linux 2023 (совместимый с Amazon Linux 2)
* **Тип:** t3.micro
* **Подсеть:** public-subnet-1
* **Auto-assign public IP:** Enabled

Создан security group `project-sg`:

#### **Inbound:**

| Протокол | Порт | Источник  |
| -------- | ---- | --------- |
| SSH      | 22   | My IP     |
| HTTP     | 80   | 0.0.0.0/0 |

#### **Outbound:**

* All traffic → 0.0.0.0/0

В UserData добавлен скрипт установки Nginx + PHP:

*(скрипт приведён в задании)*

После запуска инстанса веб-сервер успешно открылся по публичному IP.

![4](screenshots/4.jpg)

---

### **Шаг 3. Создание AMI**

Создан образ системы:

* **Name:** `project-web-server-ami`

#### **Вопрос: Что такое image и чем он отличается от snapshot?**

* **AMI** — это полный образ инстанса (ОС, софт, конфиги).
* **Snapshot** — это копия EBS-диска.
* **AMI может включать один или несколько snapshot-ов**.

#### **Применение AMI:**

* запуск множества одинаковых инстансов
* быстрое восстановление
* автоматизация через ASG

![6](screenshots/6.jpg)
![7](screenshots/7.jpg)

---

### **Шаг 4. Создание Launch Template**

Создан Launch Template:

* **Name:** project-launch-template(тут я случайно создал с дефолтным названием)
* **AMI:** project-web-server-ami
* **Instance type:** t3.micro
* **Security group:** project-sg
* **Detailed Monitoring:** Enabled

#### **Вопрос: Чем Launch Template отличается от Launch Configuration?**

| Launch Configuration   | Launch Template                                 |
| ---------------------- | ----------------------------------------------- |
| Устаревшая технология  | Новый и рекомендуемый способ                    |
| Нельзя изменять        | Поддерживает версии                             |
| Ограниченные настройки | Поддерживает всё, включая Spot, metadata и т.д. |

![8](screenshots/8.jpg)

---

### **Шаг 5. Создание Target Group**

Создано:

* **Target Group:** project-target-group
* **Тип:** Instances
* **Протокол:** HTTP:80
* **VPC:** project-vpc

#### **Вопрос: зачем нужен Target Group?**

* Target Group сообщает Load Balancer-у, **куда направлять трафик**.
* Хранит список инстансов и их статусов (healthy / unhealthy).

![9](screenshots/9.jpg)

---

### **Шаг 6. Создание Application Load Balancer**

Создан ALB:

* **Name:** project-alb
* **Scheme:** Internet-facing
* **Subnets:** две публичные
* **Listener:** HTTP:80
* **Default action:** Forward to project-target-group

#### **Вопрос: чем отличаются Internet-facing и Internal?**

* **Internet-facing** — имеет публичные IP, принимает трафик из интернета.
* **Internal** — работает только внутри VPC.

#### **Вопрос: что такое Default action?**

Это правило, которое указывает:

> КУДА направлять трафик, если другие правила не совпали.

Типы:

* `forward` (передать в TG)
* `redirect`
* `fixed-response`

![10](screenshots/10.jpg)
![11](screenshots/11.jpg)

---

### **Шаг 7. Создание Auto Scaling Group**

Создана ASG:

* **Name:** project-auto-scaling-group
* **Launch template:** project-launch-template
* **Subnets:** приватные (private-subnet-1, private-subnet-2)

#### Почему выбираются приватные подсети?

Потому что инстансы должны работать **за Load Balancer-ом**, а не быть напрямую видимыми из интернета.

#### Availability Zone distribution: Balanced best effort — для равномерного распределения нагрузки по зонам.

Интеграция:

* **Attach to existing load balancer → project-target-group**

Настройки размеров:

* **Min:** 2
* **Desired:** 2
* **Max:** 4

Scaling policy:

* **Target tracking**
* **CPU Utilization: 50%**
* **Warm-up period: 60 sec**

#### Что такое warm-up period?

Время, которое AWS ждёт после запуска нового инстанса, прежде чем учитывать его метрики.

![12](screenshots/12.jpg)

---

### **Шаг 8. Тестирование Application Load Balancer**

По DNS ALB открывается веб-страница.

При обновлении страницы видны различные hostname вида:

* `ip-10-0-3-54.ec2.internal`
* `ip-10-0-4-23.ec2.internal`

#### Почему IP меняется?

Потому что каждый запрос может попадать на **разные инстансы**, а их private hostname отображается в ответе.

![13](screenshots/13.jpg)
![14](screenshots/14.jpg)

---

### **Шаг 9. Тестирование Auto Scaling**

1. В CloudWatch → Alarms видно два Alarm-а: High CPU и Low CPU.
2. Запущена нагрузка:

```
http://<ALB-DNS>/load?seconds=60
```

открыто **7 вкладок**, что вызывает рост CPU.

3. Через 2–3 минуты Alarm переходит в состояние **ALARM**.
4. Auto Scaling Group автоматически создаёт новый инстанс.
5. В EC2 → Instances видно, что число инстансов увеличилось.

![15](screenshots/15.jpg)
![16](screenshots/16.jpg)

#### Вопрос: какую роль сыграл Auto Scaling?

* Auto Scaling обнаружил высокую нагрузку через CloudWatch
* Автоматически добавил новые EC2-инстансы
* Обеспечил стабильную работу приложения и равномерное распределение трафика

---

## **3. Список использованных источников**

1. Amazon Web Services Documentation
2. AWS EC2 User Guide
3. AWS VPC Guide
4. AWS Elastic Load Balancing Documentation
5. AWS Auto Scaling Documentation
6. Материалы лабораторной работы

---

## **4. Вывод**

В ходе лабораторной работы была развернута полноценная высокодоступная архитектура AWS:

* создана VPC с подсетями
* настроен веб-сервер
* подготовлен образ AMI
* создан Launch Template
* настроены Target Group и Load Balancer
* развернута Auto Scaling Group
* выполнено тестирование нагрузки через CloudWatch

Инфраструктура корректно масштабируется под нагрузкой и обеспечивает отказоустойчивость.

Работа продемонстрировала практические навыки настройки AWS и взаимодействия между основными облачными компонентами.