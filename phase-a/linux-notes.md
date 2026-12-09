# Linux: терминал (неделя 1)

## Навигация и файлы
- `pwd` — текущий каталог
- `ls -la` — список с правами и скрытыми файлами
- `cd /tmp` — переход
- `mkdir -p demo/sub` — создать вложенные папки
- `touch a.txt` — создать пустой файл
- `cp a.txt copy.txt` — копировать
- `mv b.txt sub/` — переместить
- `chmod 644 a.txt` — права rw-r--r--
- `find . -name "*.txt"` — поиск по имени

## Система
- `cat /etc/os-release` → Ubuntu 24.04.4 LTS
- `whoami` → egor
- `id` — uid/gid

День 2
## Процессы
- `ps aux | grep bash` — найти процессы bash
- `top -b -n1` — снимок процессов
- сигналы: SIGTERM (15), SIGKILL (9), SIGHUP (1)

## Права
- `chmod 644` → rw-r--r--
- `chmod 755` → rwxr-xr-x
- `chmod 600` → rw-------
- `df -h` — свободное место
- `du -sh /var/log` — размер каталога
## Сеть
- `dig example.com +short` — DNS-резолв (несколько A-записей → несколько IP)
- `ss -tulnp` — слушающие порты (современная замена `netstat -tulnp`)
- `-p` требует root для показа имён процессов

## Текстовые утилиты
- `grep <pattern> <file>` — поиск по файлу
- `grep -i` — без учёта регистра
- `head -N` — первые N строк
- `wc -l <file>` — число строк
- `sort -u` — сортировка + уникальные
- `cut -d: -f1` — вырезать поле (реже нужен, см. `awk`)

## systemd / логи / nginx (кратко)
- `systemctl status <service>` — состояние сервиса
- `systemctl start|stop|restart <service>` — управление
- `systemctl enable <service>` — автозапуск при загрузке
- `journalctl -u <service>` — логи сервиса
- `journalctl -f` — «хвост» логов в реальном времени
- `tail -f /var/log/nginx/access.log` — следить за логом nginx
- `nginx -t` — проверить конфиг nginx
- `systemctl reload nginx` — применить конфиг без рестарта
