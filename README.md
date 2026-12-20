# Домашнее задание к занятию "`Подъем инфраструктуры в облаке`" - `Федоров Дмитрий`

### Задание 1

**Повторить демонстрацию лекции (развернуть vpc, 2 веб сервера, бастион сервер).**

1. Создать сервисный аккаунт в облаке. Выдать права editor
2. Выпустить авторизованный ключ для этого аккаунта и скачать его по пути ~/.authorized_key.json . 
3. Вписать в переменные cloud_id и folder_id в variables.tf
4. Изменить ssh-ключ в файле cloud-init.yml (ssh-keygen -t ed25519). cp terraformrc ~/.terraformrc
5. terraform init && terraform apply
6. rm ~/.ssh/known_hosts. Выполнить playbook ANSIBLE_HOST_KEY_CHECKING=False ansible-playbook -i ./hosts.ini test.yml
7. По окончании выполнить terraform destroy

https://www.jeffgeerling.com/blog/2022/using-ansible-playbook-ssh-bastion-jump-host

Настройка доступа по ssh через ssh config: 
~/.ssh/config
```
Host 89.169.142.236  #адрес вашего бастиона
   User user

Host 10.0.*
        ProxyJump 89.169.142.236
        User user

Host *.ru-central1.internal
        ProxyJump 89.169.142.236
        User user

```

Или более простой для понимания, но менее удобный для частого применения: ssh -J <jump server> <remote server>

<details>

<summary>Ответ</summary>

![image](img/01.png)


```yaml

```

</details>


---


### Задание 2

1. С помощью ansible подключиться к web-a и web-b , установить на них nginx.(написать нужный ansible playbook)


<details>

<summary>Ответ</summary>

![image](img/01.png)


```yaml

```

</details>


---


2. Провести тестирование и приложить скриншоты развернутых в облаке ВМ, успешно отработавшего ansible playbook.


<details>

<summary>Ответ</summary>

![image](img/01.png)


```yaml

```

</details>


---

### Задание 3*