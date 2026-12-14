# Домашнее задание к занятию "`Система мониторинга Zabbix`" - `Брусенцева Злата`


### Инструкция по выполнению домашнего задания

   1. Сделайте `fork` данного репозитория к себе в Github и переименуйте его по названию или номеру занятия, например, https://github.com/имя-вашего-репозитория/git-hw или  https://github.com/имя-вашего-репозитория/7-1-ansible-hw).
   2. Выполните клонирование данного репозитория к себе на ПК с помощью команды `git clone`.
   3. Выполните домашнее задание и заполните у себя локально этот файл README.md:
      - впишите вверху название занятия и вашу фамилию и имя
      - в каждом задании добавьте решение в требуемом виде (текст/код/скриншоты/ссылка)
      - для корректного добавления скриншотов воспользуйтесь [инструкцией "Как вставить скриншот в шаблон с решением](https://github.com/netology-code/sys-pattern-homework/blob/main/screen-instruction.md)
      - при оформлении используйте возможности языка разметки md (коротко об этом можно посмотреть в [инструкции  по MarkDown](https://github.com/netology-code/sys-pattern-homework/blob/main/md-instruction.md))
   4. После завершения работы над домашним заданием сделайте коммит (`git commit -m "comment"`) и отправьте его на Github (`git push origin`);
   5. В личном кабинете прикрепите и отправьте ссылку на решение в виде md-файла в вашем Github.
   6. Любые вопросы по выполнению заданий спрашивайте в разделе “Вопросы по заданию” в личном кабинете.
   
Желаем успехов в выполнении домашнего задания!
   
### Дополнительные материалы, которые могут быть полезны для выполнения задания

1. [Руководство по оформлению Markdown файлов](https://gist.github.com/Jekins/2bf2d0638163f1294637#Code)

---

### Задание 1

# Установка Zabbix Server на Debian 11

## Описание

В рамках работы были установлены PostgreSQL 13, Zabbix Server 6.0, Zabbix Web Frontend и Apache2 на виртуальной машине Yandex Cloud под управлением Debian 11.

## Использованные команды

### 1. Обновление списка пакетов и установка PostgreSQL

```bash
apt update
apt install -y postgresql postgresql-contrib
```
Назначение: обновление списка пакетов и установка PostgreSQL для хранения данных мониторинга.

### 2. Подключение репозитория Zabbix

```bash
cd /tmp
wget https://repo.zabbix.com/zabbix/7.0/debian/pool/main/z/zabbix-release/zabbix-release_latest_7.0+debian11_all.deb
dpkg -i zabbix-release_latest_7.0+debian11_all.deb
sed -i 's#zabbix/7.0/debian#zabbix/6.0/debian#g' /etc/apt/sources.list.d/zabbix.list
apt update
```
Назначение: подключение официального репозитория Zabbix и получение пакетов совместимой с Debian 11 версии 6.0.

### 3. Установка Zabbix и Apache

```bash
apt install -y zabbix-server-pgsql zabbix-frontend-php zabbix-apache-conf zabbix-sql-scripts zabbix-agent apache2
```
Назначение: установка сервера Zabbix, веб-интерфейса, SQL-скриптов, агента мониторинга и веб-сервера Apache.

### 4. Создание базы данных PostgreSQL

```bash
su - postgres -c "createuser --pwprompt zabbix"
su - postgres -c "createdb -O zabbix zabbix"
```
Назначение: создание пользователя и базы данных для работы Zabbix.

### 5. Импорт структуры базы данных

```bash
su - postgres -c "zcat /usr/share/zabbix-sql-scripts/postgresql/server.sql.gz | psql zabbix"
```
Назначение: импорт таблиц и начальной структуры Zabbix в PostgreSQL.

### 6. Настройка прав доступа к базе данных

```bash
su - postgres -c "psql -d zabbix -c 'DO \$\$ DECLARE r RECORD; BEGIN FOR r IN SELECT tablename FROM pg_tables WHERE schemaname = '\''public'\'' LOOP EXECUTE format('\''ALTER TABLE public.%I OWNER TO zabbix'\'', r.tablename); END LOOP; END \$\$;'"

su - postgres -c "psql -d zabbix -c 'DO \$\$ DECLARE r RECORD; BEGIN FOR r IN SELECT sequencename FROM pg_sequences WHERE schemaname = '\''public'\'' LOOP EXECUTE format('\''ALTER SEQUENCE public.%I OWNER TO zabbix'\'', r.sequencename); END LOOP; END \$\$;'"
```
Назначение: передача владения таблицами и последовательностями пользователю zabbix для обеспечения доступа сервера к базе данных.

### 7. Настройка Zabbix Server

```bash
nano /etc/zabbix/zabbix_server.conf
```

В конфигурационный файл добавлены параметры:

```ini
DBName=zabbix
DBUser=zabbix
DBPassword=МОЙ_ПАРОЛЬ
```

Назначение: настройка подключения Zabbix Server к базе данных PostgreSQL.

### 8. Запуск и включение служб

```bash
systemctl enable zabbix-server apache2
systemctl restart zabbix-server apache2
systemctl status zabbix-server --no-pager
systemctl status apache2 --no-pager
```
Назначение: включение автоматического запуска служб, их перезапуск и проверка работоспособности.

## Проверка работы

Веб-интерфейс Zabbix доступен по адресу:

```text
http://89.169.152.235/zabbix
```

После установки выполнен вход в веб-интерфейс Zabbix.

## Скриншот


![Вход в веб-интерфейс Zabbix]
<img width="2867" height="1528" alt="image" src="https://github.com/user-attachments/assets/9bfb52d9-1828-4cb4-81d7-bbf2793d3733" />


---

### Задание 2

Установка и подключение Zabbix Agent на два хоста

### Использованные команды

1. **Первый хост (`Zabbix server` — локальный агент на сервере мониторинга):**
   Установлен и запущен в рамках Задания 1 (`apt install -y zabbix-agent`), в `/etc/zabbix/zabbix_agentd.conf` заданы стандартные параметры (`Server=127.0.0.1`, `ServerActive=127.0.0.1`, `Hostname=Zabbix server`).

2. **Второй хост (`zlolinux` — виртуальная машина на Ubuntu):**
   * Установка пакета `zabbix-agent` и настройка подключения к облачному Zabbix Server (`89.169.152.235`):
   ```bash
   apt update && apt install -y zabbix-agent
   sed -i 's/^Server=127.0.0.1/Server=89.169.152.235/' /etc/zabbix/zabbix_agentd.conf
   sed -i 's/^ServerActive=127.0.0.1/ServerActive=89.169.152.235/' /etc/zabbix/zabbix_agentd.conf
   sed -i 's/^Hostname=Zabbix server/Hostname=zlolinux/' /etc/zabbix/zabbix_agentd.conf
   systemctl restart zabbix-agent && systemctl enable zabbix-agent
   ```
   * Проверка работы службы и журнала `zabbix-agent`:
   ```bash
   tail -n 20 /var/log/zabbix-agent/zabbix_agentd.log
   ```

### Результаты выполнения

1. **Подключённые хосты в разделе `Data collection (Configuration) -> Hosts`:**
![Подключённые хосты Zabbix]
<img width="2867" height="1528" alt="image" src="https://github.com/user-attachments/assets/9bfb52d9-1828-4cb4-81d7-bbf2793d3733" />
<img width="2868" height="1119" alt="image" src="https://github.com/user-attachments/assets/83146822-0bde-477a-98a6-fc3daca1767c" />

3. **Лог работы `zabbix-agent` на втором хосте (`zlolinux`):**
![Лог Zabbix Agent](img/3-zabbix-agent-log.png)
<img width="2847" height="1548" alt="image" src="https://github.com/user-attachments/assets/66cbe7ce-d19a-40fa-84aa-0f0ddd119489" />

4. **Поступающие метрики с обоих хостов в разделе `Monitoring -> Latest data`:**
![Latest data с обоих хостов](img/4-zabbix-latest-data.png)
<img width="1424" height="1153" alt="image" src="https://github.com/user-attachments/assets/3995ec76-46bb-4f7f-b9a2-5d8b63a7139b" />



`
