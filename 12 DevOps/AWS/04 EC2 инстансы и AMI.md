---
status: 🔴 не начал
---
# EC2: инстансы, AMI и User Data

> [!core] Одной фразой
> EC2 — виртуальный сервер в AWS. Его запускают из шаблона (AMI), выбирают размер (instance type), закрывают security group и выдают IAM-роль, чтобы приложение получало доступ к AWS без ключей.

## Как работает

Из чего состоит запуск инстанса:
- **AMI** — шаблон диска: ОС и предустановленный софт;
- **instance type** — CPU и память: `t3.micro`, `t3.medium`, `m6i.large`;
- **security group** — firewall на уровне инстанса: какие порты и откуда открыты;
- **EBS** — диск, который живёт отдельно от инстанса и переживает остановку;
- **key pair** — SSH-ключ для входа;
- **User Data** — скрипт, который выполняется при первом запуске;
- **instance profile** — IAM-роль инстанса.

**Остановка и запуск (stop/start):** EBS-диск сохраняется, но инстанс может оказаться на другом железе и **получает новый публичный IP**. Постоянный адрес — **Elastic IP** или, лучше, балансировщик перед инстансами.

## Пример: запуск с User Data

```bash
#!/bin/bash
# User Data: runs once as root on first boot
dnf install -y docker
systemctl enable --now docker
aws ecr get-login-password --region eu-central-1 \
  | docker login --username AWS --password-stdin 123456789012.dkr.ecr.eu-central-1.amazonaws.com
docker run -d --restart=always -p 80:3000 \
  123456789012.dkr.ecr.eu-central-1.amazonaws.com/my-api:1.4.2
```

```bash
aws ec2 describe-instances
aws ec2 stop-instances  --instance-ids i-1234567890abcdef0
aws ec2 start-instances --instance-ids i-1234567890abcdef0
```

**Почему так:**
1. Сервер настраивается скриптом, а не руками по SSH. Любой новый инстанс в Auto Scaling Group поднимется одинаково.
2. `aws ecr get-login-password` берёт права из IAM-роли инстанса, поэтому образ скачивается без ключей на сервере.
3. Ещё надёжнее — собрать свой AMI заранее: инстанс стартует быстрее и не зависит от внешних репозиториев при загрузке.

> [!interview] На собесе спросят
> - **«Типичные ошибки с EC2?»** Порт 22 открыт для `0.0.0.0/0`, access keys в конфиге приложения, нет health checks и алертов в CloudWatch.
> - **«Как зайти на инстанс без открытого SSH?»** Через AWS Systems Manager Session Manager: доступ по IAM, порт 22 вообще не открыт.
> - **«Что потеряется при stop/start?»** Публичный IP и данные на instance store (локальный временный диск). Данные на EBS сохранятся.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Из чего состоит запуск EC2-инстанса?
> - Что такое User Data и зачем настраивать сервер скриптом?
> - Что сохранится, а что потеряется при остановке и запуске инстанса?
> - Какие ошибки с EC2 чаще всего встречаются в production?
>
> Ответы — в [[AWS — карточки|карточках]] (колода `devops/aws`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[03 STS и временные credentials\|STS]] | [[00 AWS\|AWS]] | [[05 VPC подсети и security groups\|VPC]] |

**Подробно в справочнике:**
- [[EC2 for Interviews#EC2 basics|EC2 basics]]
- [[EC2 for Interviews#Important components|Important components]]
- [[EC2 for Interviews#Interview pitfalls|Interview pitfalls]]
