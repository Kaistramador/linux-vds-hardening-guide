## Операторы Bash («Клей»), потоки и спецсимволы

| Команда | EN | RU | Пример |
| :--- | :--- | :--- | :--- |
| `>   >>   <` | Redirect stdout (overwrite / append) & stdin | Перенаправление стандартных потоков: `>` записывает вывод в файл (стирая старое), `>>` дописывает в конец файла, `<` подаёт содержимое файла на вход команде. | `ls -la > files.txt ; echo "done" >> files.txt ; wc -l < files.txt` |
| `2>   2>&1   &>   /dev/null` | Redirect stderr, merge streams & black hole | Управление потоком ошибок: `2>` перенаправляет только ошибки, `2>&1` (или коротко `&>`) объединяет ошибки с обычным выводом, `/dev/null` — «чёрная дыра» для скрытия лишнего вывода. | `find / -name "*.conf" 2> /dev/null ; ./backup.sh > run.log 2>&1` |
| `\|   tee` | Pipe & T-splitter (tee) | Конвейер `\|` передаёт вывод левой команды на вход правой; `tee` одновременно выводит результат на экран и сохраняет в файл (`tee -a` дописывает). | `docker ps \| grep awg ; sudo ufw status \| tee firewall.txt` |
| `&&   \|\|   ;` | Logical AND, OR & Command Separator | Цепочки команд: `&&` выполнит вторую, только если первая успешна; `\|\|` — только если первая упала с ошибкой; `;` — выполнит строго по очереди независимо от ошибок. | `mkdir -p ~/practice && cd ~/practice ; cd ~/test \|\| mkdir ~/test` |
| `&   nohup   bg / fg` | Background execution & job control | Управление фоновыми задачами: `&` запускает команду в фоне, `nohup` не даёт ей упасть при закрытии SSH, `jobs`/`bg`/`fg` показывают и возвращают задачи. | `nohup python3 bot.py > bot.log 2>&1 & ; jobs && fg %1` |
| `~   .   ..   -` | Path shortcuts (home, current, parent, previous) | Сокращения путей: `~` — домашняя папка (`/home/devops`), `.` — текущая папка, `..` — на уровень выше, `cd -` — возврат в предыдущую папку. | `cd ~/practice && ./script.sh ; cd .. && cd -` |
| `*   ?   {a,b}` | Wildcards (globbing) & brace expansion | Маски и генерация имён: `*` — любые символы, `?` — ровно один символ, `{...}` — быстрое создание списков файлов или папок. | `rm -i *.tmp ; mkdir -p lesson-{1..5}` |
| `'...'   "..."   \   $(...)` | Quotes, escape & command substitution | Одинарные `'...'` передают текст буквально; двойные `"..."` раскрывают переменные `$USER` и подстановку `$(команда)`; `\` экранирует спецсимвол или переносит строку. | `echo "Host: $(hostname), User: $USER" ; echo 'Literal $USER'` |
| `xargs` | Build and execute command lines from stdin | Превращает строки из конвейера `\|` в аргументы для следующей команды (незаменим в связке с `find` и `grep`). | `find . -name "*.log" \| xargs rm -f` |
## Горячие клавиши Shell, Терминала и редакторов

| Команда | EN | RU | Пример |
| :--- | :--- | :--- | :--- |
| `Tab  /  Tab × 2` | Autocomplete & list suggestions | Главная клавиша Linux: один раз дописывает команду/файл/папку, два раза показывает все возможные варианты. | `cd ~/pra<Tab>` |
| `Ctrl + C  /  Ctrl + D` | Interrupt process (SIGINT) / End of File (EOF) | `Ctrl+C` немедленно прерывает зависшую команду или сбрасывает строку; `Ctrl+D` закрывает сессию/терминал (на пустой строке, аналог `exit`). | `ping 8.8.8.8  # затем Ctrl+C` |
| `Ctrl + R` | Reverse interactive history search | Поиск по истории прошлых команд: нажали → ввели часть команды (`ufw`, `docker`) → повторный `Ctrl+R` листает, `Enter` запускает, `→` редактирует. | `Ctrl+R → ufw → Enter` |
| `Ctrl + A  /  Ctrl + E` | Move cursor to Start / End of line | Мгновенный прыжок курсора в самое начало (`A`) или в самый конец (`E`) текущей строки (вместо стрелок). | `Ctrl+A → дописать sudo → Enter` |
| `Ctrl + W  /  Ctrl + U  /  Ctrl + K` | Delete word / to start / to end of line | Быстрая очистка строки: `Ctrl+W` удаляет слово слева, `Ctrl+U` — всё до начала строки, `Ctrl+K` — всё до конца строки. | `Ctrl+U  # очистить кривую команду` |
| `Ctrl + L` | Clear terminal screen | Мгновенно очищает экран терминала (быстрее, чем печатать `clear`). | `Ctrl+L` |
| `Alt + .  (или !$)` | Insert last argument of previous command | Вставляет последний аргумент предыдущей команды — экономит время при создании папки и переходе в неё. | `mkdir lesson-1 && cd <Alt+.>` |
| `Ctrl + Z` | Suspend foreground process (SIGTSTP) | Ставит текущий процесс на паузу и возвращает в консоль (продолжить: `fg` или `bg`). | `Ctrl+Z → jobs → fg` |
| `nano: Ctrl+O / Ctrl+X / Ctrl+W / Ctrl+K / Ctrl+U` | Nano editor essentials (Save / Exit / Search / Cut / Paste) | Базовые клавиши редактора `nano`: `Ctrl+O` сохранить, `Ctrl+X` выйти, `Ctrl+W` найти текст, `Ctrl+K` вырезать строку, `Ctrl+U` вставить. | `sudo nano /etc/ssh/sshd_config` |
| `less / man: /  n  N  g  G  q` | Pager navigation (Search, Next, Top, Bottom, Quit) | Навигация в `less`, `man` и `journalctl`: `/слово` поиск, `n`/`N` следующее/предыдущее совпадение, `g`/`G` в начало/конец, `q` выход. | `journalctl -u ssh  # внутри: G, /Failed, q` |
| `vim: i  Esc  :w  :q  :wq  :q!` | Vim survival kit (Insert, Normal, Save, Quit) | Минимальный набор, чтобы не застрять в `vim`: `i` режим ввода, `Esc` выход в команды, `:wq` сохранить и выйти, `:q!` выйти без сохранения. | `Esc → :q! → Enter` |
## Файлы и директории

| Команда | EN | RU | Пример |
| :--- | :--- | :--- | :--- |
| `pwd` | Print Working Directory | Показывает полный абсолютный путь к текущей папке. | `pwd` |
| `ls -lah` | List directory contents (long, all, human) | Показывает все файлы (`-a` включая скрытые), права и даты (`-l`), размеры в КБ/МБ/ГБ (`-h`). | `ls -lah ~/practice` |
| `cd` | Change Directory | Переход в указанную директорию (просто `cd` без аргументов возвращает в домашнюю папку `~`). | `cd /var/log ; cd ~` |
| `mkdir -p` | Make Directory (with parents) | Создаёт папку и всю цепочку вложенных папок без ошибки, если они уже существуют. | `mkdir -p ~/practice/week1/logs` |
| `touch` | Create empty file / update timestamp | Создаёт пустой файл или обновляет дату последнего изменения существующего. | `touch .env notes.md` |
| `cp -r` | Copy files and directories (recursive) | Копирует файлы; флаг `-r` обязателен для копирования папок целиком. | `cp -r ./configs ./configs.bak` |
| `mv` | Move or rename files | Перемещает или переименовывает файлы и директории. | `mv old.conf new.conf` |
| `rm -rf` | Remove (recursive, force) | Безвозвратно удаляет файлы и папки без подтверждения. Всегда проверяйте путь перед запуском! | `rm -rf ./temp_build` |
| `ln -s` | Create Symbolic Link | Создаёт символическую ссылку (ярлык) на файл или директорию. | `ln -s /etc/nginx/sites-available/app /etc/nginx/sites-enabled/` |
| `tree -L 2` | Display directory tree (depth limit) | Красиво выводит структуру папок в виде дерева (флаг `-L 2` ограничивает глубину до 2 уровней). | `tree -L 2 ~/practice` |
| `stat / file` | File metadata & file type | `stat` показывает полные метаданные (права, inode, даты); `file` определяет реальный тип файла независимо от расширения. | `stat ~/.ssh/id_ed25519 ; file /bin/bash` |
## Текст, поиск и архивы

| Команда | EN | RU | Пример |
| :--- | :--- | :--- | :--- |
| `cat / tac` | Concatenate (top-down / reverse) | `cat` выводит весь небольшой файл целиком; `tac` выводит строки в обратном порядке (снизу вверх). | `cat ~/.ssh/id_ed25519.pub ; tac app.log \| head -n 5` |
| `head / tail -f` | First / Last lines (Follow live) | Показывает первые (`head`) или последние (`tail`) строки; `tail -f` следит за новыми строками лога в реальном времени. | `tail -f -n 50 /var/log/nginx/error.log` |
| `less` | Interactive file pager | Открывает большие файлы для быстрого чтения и поиска постранично без загрузки целиком в RAM. | `less /var/log/auth.log` |
| `grep -rnI` | Global Regular Expression Print | Ищет текст по файлам: `-r` рекурсивно, `-n` номер строки, `-I` пропуск бинарных файлов (`-i` без учёта регистра). | `grep -rnI "PermitRootLogin" /etc/ssh/` |
| `find` | Search files in directory hierarchy | Ищет файлы и папки по имени, типу (`-type f/d`), размеру (`-size`) и времени изменения (`-mtime`). | `find /var/log -type f -name "*.log" -size +10M` |
| `wc / sort / uniq` | Word count, Sort & Unique | Классическая связка анализа логов: `wc -l` считает строки, `sort` сортирует, `uniq -c` убирает дубли и считает повторы. | `sort ips.txt \| uniq -c \| sort -nr \| head -n 10` |
| `cut / awk / sed` | Extract columns & stream edit | `cut` режет по разделителю, `awk` вытаскивает колонки из таблиц/логов, `sed -i` заменяет текст прямо внутри файла. | `awk '{print $1, $9}' access.log ; sed -i 's/debug=true/debug=false/g' .env` |
| `diff` | Compare files line by line | Показывает точные отличия между двумя файлами или конфигами (флаг `-u` — удобный unified-формат как в Git). | `diff -u nginx.conf.bak nginx.conf` |
| `tar -czvf / -xzvf` | Tape Archive (create / extract gzip) | Упаковывает (`-c`) или распаковывает (`-x`) сжатый архив `.tar.gz` (`-z` gzip, `-v` подробно, `-f` имя файла). | `tar -czvf backup.tar.gz ./practice ; tar -xzvf backup.tar.gz -C /tmp/` |
| `gzip / unzip` | Compress .gz / Extract .zip | `gzip` сжимает файл в `.gz` (`gunzip` распаковывает); `unzip` распаковывает привычные `.zip` архивы. | `gzip access.log ; unzip archive.zip -d ./out` |
## Пользователи, права, процессы и службы

| Команда | EN | RU | Пример |
| :--- | :--- | :--- | :--- |
| `whoami / id` | Current user & UID/GID/groups | `whoami` выводит имя текущего пользователя; `id` показывает его UID, GID и список групп (`sudo`, `docker`). | `whoami && id` |
| `sudo / su` | Superuser Do / Switch User | `sudo` запускает одну команду с правами `root`; `su - user` переключает сессию на другого пользователя. | `sudo ufw status ; sudo -i` |
| `chmod` | Change File Mode (permissions) | Меняет права доступа: `600` для приватных SSH-ключей, `644` для файлов, `755` для папок, `+x` для скриптов. | `chmod 600 ~/.ssh/id_ed25519 ; chmod +x deploy.sh` |
| `chown` | Change File Owner and Group | Меняет владельца и группу файла или папки (флаг `-R` применяет рекурсивно ко всем вложенным файлам). | `sudo chown -R devops:devops ~/practice` |
| `useradd / usermod / passwd` | User account management | Создание пользователя (`useradd -m`), добавление в группы (`usermod -aG docker devops`) и смена пароля (`passwd`). | `sudo usermod -aG docker devops ; passwd` |
| `apt update / install / remove` | Advanced Package Tool (Ubuntu/Debian) | Обновляет индекс пакетов, ставит программы (`install`), удаляет (`remove`) и чистит ненужные зависимости (`autoremove`). | `sudo apt update && sudo apt install -y htop tree jq` |
| `ps aux` | Process Status (all users) | Показывает все запущенные процессы, их PID, владельца, потребление CPU и RAM. | `ps aux \| grep python` |
| `top / htop` | Interactive Process Monitor | Живой монитор загрузки CPU, RAM, SWAP и процессов в реальном времени (`htop` удобнее и нагляднее). | `htop` |
| `kill / pkill` | Terminate processes by PID or name | `kill PID` мягко завершает процесс (`kill -9 PID` — жёстко); `pkill` убивает процесс по имени. | `kill -9 14820 ; pkill -f bot.py` |
| `df -h / du -sh` | Disk Free / Disk Usage (human) | `df -h` показывает свободное место на дисках; `du -sh *` показывает размер каждой папки в текущем каталоге. | `df -h ; du -sh * \| sort -h` |
| `free -h` | Memory & Swap usage | Показывает объём занятой, свободной и доступной оперативной памяти (RAM) и SWAP. | `free -h` |
| `uptime / uname -a` | System uptime & Kernel info | `uptime` показывает время работы и Load Average; `uname -a` выводит версию ядра Linux и архитектуру. | `uptime && uname -a` |
| `systemctl` | Systemd Service Control | Управляет службами: `status`, `start`, `stop`, `restart`, `reload`, `enable --now` (автозапуск). | `sudo systemctl status ssh ; sudo systemctl reload nginx` |
| `journalctl` | Query Systemd Journal logs | Читает системные логи служб: `-u` имя службы, `-f` в реальном времени, `-n 50` последние 50 строк, `--since` по времени. | `sudo journalctl -u docker -n 50 -f` |
| `crontab -e` | Edit Cron scheduled jobs | Открывает таблицу расписания автоматических задач (мин час день мес день_недели команда). | `crontab -e ; # 0 3 * * * /home/devops/backup.sh` |
| `env / export` | Environment Variables | `env` выводит все переменные окружения; `export` задаёт переменную для текущей сессии и дочерних процессов. | `export APP_ENV=production ; env \| grep APP_` |
## Сеть, SSH и безопасность VDS

| Команда | EN | RU | Пример |
| :--- | :--- | :--- | :--- |
| `ssh` | Secure Shell client | Подключается к удалённому Linux-серверу по зашифрованному каналу (удобно использовать алиасы из `~/.ssh/config`). | `ssh devops@45.9.120.106 ; ssh zixelent` |
| `ssh-keygen / ssh-copy-id` | Generate & install SSH keys | `ssh-keygen` создаёт пару ключей (`ed25519`); `ssh-copy-id` копирует публичный ключ на сервер для входа без пароля. | `ssh-keygen -t ed25519 -C "devops@vds" ; ssh-copy-id devops@45.9.120.106` |
| `scp / rsync` | Secure Copy / Remote Sync | `scp` быстро копирует отдельные файлы по SSH; `rsync -avz` умная синхронизация папок (передаёт только изменения). | `scp ./backup.sql zixelent:~/practice/ ; rsync -avz ./site/ zixelent:~/site/` |
| `ip a / ip r` | IP Addresses & Routing Table | `ip a` показывает сетевые интерфейсы и IP-адреса; `ip r` выводит таблицу маршрутизации и шлюз по умолчанию. | `ip a ; ip r` |
| `ping / traceroute` | ICMP Reachability & Network Path | `ping` проверяет доступность и задержку (мс); `traceroute` (или `mtr`) показывает весь маршрут пакетов до узла. | `ping -c 4 45.9.120.106 ; traceroute 1.1.1.1` |
| `ss -tulpn` | Socket Statistics (listening ports) | Показывает все открытые TCP/UDP порты на сервере и какие именно процессы их слушают. | `sudo ss -tulpn` |
| `curl / wget` | HTTP Client & File Downloader | `curl` отправляет HTTP/API-запросы (`-I` заголовки, `-X POST -d` JSON); `wget` скачивает файлы по URL. | `curl -I https://github.com ; wget https://example.com/archive.tar.gz` |
| `dig / nslookup` | DNS Lookup Utilities | Проверяет DNS-записи домена (A, AAAA, CNAME, MX, TXT) и скорость ответа DNS-сервера. | `dig +short github.com ; nslookup google.com` |
| `ufw` | Uncomplicated Firewall | Управляет фаерволом Ubuntu: `status`, `allow 443/tcp`, `delete allow 8443/tcp`, `enable`. | `sudo ufw status verbose ; sudo ufw allow 443/tcp` |
| `fail2ban-client` | Fail2Ban Intrusion Prevention | Показывает статус защиты от перебора паролей и список заблокированных IP-адресов. | `sudo fail2ban-client status sshd` |
| `sshd -T` | Test & dump active SSHD config | Выводит итоговые активные параметры SSH-сервера — главный инструмент для аудита hardening. | `sudo sshd -T \| grep -E "^(permitrootlogin\|passwordauthentication)"` |
## Git и GitHub

| Команда | EN | RU | Пример |
| :--- | :--- | :--- | :--- |
| `git init / clone` | Initialize or Clone repository | `git init` создаёт новый локальный репозиторий; `git clone` скачивает готовый проект с GitHub/GitLab. | `git init ; git clone https://github.com/user/repo.git` |
| `git status / diff` | Working tree status & changes | `git status` показывает текущую ветку и изменённые файлы; `git diff` показывает построчную разницу до коммита. | `git status ; git diff` |
| `git add / commit` | Stage & Commit snapshot | `git add` добавляет файлы в индекс; `git commit -m` фиксирует изменения в истории с понятным описанием. | `git add cheatsheet.md ; git commit -m "Add Linux hotkeys"` |
| `git push / pull / fetch` | Sync with Remote repository | `push` отправляет коммиты на GitHub, `pull` скачивает и сразу вливает изменения, `fetch` только проверяет обновления. | `git pull origin main ; git push origin main` |
| `git log --oneline --graph` | Compact visual commit history | Показывает компактную историю коммитов и ветвлений по одной строке на коммит. | `git log --oneline --graph -n 15` |
| `git branch / switch / merge` | Branching & Merging workflow | `branch` список веток, `switch -c` создать и перейти в новую ветку, `merge` влить ветку в текущую. | `git switch -c feature/api ; git switch main && git merge feature/api` |
| `git stash` | Temporarily shelve uncommitted changes | Прячет незакоммиченные правки в «карман», чтобы переключить ветку (`git stash pop` возвращает их обратно). | `git stash ; git stash pop` |
| `git reset / revert` | Undo local or public commits | `reset --soft HEAD~1` отменяет локальный коммит с сохранением кода; `revert` безопасно откатывает уже запушенный коммит. | `git reset --soft HEAD~1 ; git revert <commit-hash>` |
## Docker и Docker Compose

| Команда | EN | RU | Пример |
| :--- | :--- | :--- | :--- |
| `docker run` | Create and run a new container | Запускает контейнер: `-d` фон, `-p` порт, `-v` том, `--rm` автоудаление после выхода, `-it` интерактивный терминал. | `docker run -it --rm ubuntu:24.04 bash ; docker run -d --name web -p 8080:80 nginx` |
| `docker ps -a` | List containers (all) | Показывает работающие контейнеры (с флагом `-a` — включая остановленные и упавшие). | `docker ps -a` |
| `docker logs -f` | Fetch container logs (follow) | Читает вывод контейнера в реальном времени (`--tail 100` показывает последние 100 строк). | `docker logs -f --tail 100 amnezia-awg2` |
| `docker exec -it` | Execute command inside running container | Открывает интерактивную консоль (`bash` или `sh`) внутри уже работающего контейнера для отладки. | `docker exec -it amnezia-awg2 sh` |
| `docker stop / rm / rmi` | Stop & remove containers / images | Останавливает контейнер (`stop`), удаляет контейнер (`rm`) или удаляет ненужный образ (`rmi`). | `docker stop web && docker rm web ; docker rmi nginx:latest` |
| `docker build / images` | Build image from Dockerfile & list images | `docker build -t` собирает свой образ из `Dockerfile`; `docker images` показывает все локальные образы и их вес. | `docker build -t my-api:1.0 . ; docker images` |
| `docker volume / network` | Manage persistent volumes & networks | Управление постоянными томами данных (чтобы БД не теряла данные) и изолированными сетями контейнеров. | `docker volume ls ; docker network ls` |
| `docker compose up / down / logs` | Manage multi-container stacks | `up -d` поднимает стек в фоне, `down` останавливает и удаляет контейнеры, `logs -f` показывает общие логи. | `docker compose up -d ; docker compose logs -f api ; docker compose down` |
| `docker system prune` | Clean up unused Docker data | Освобождает место на диске: удаляет остановленные контейнеры, висячие образы и неиспользуемый кэш. | `docker system prune -af` |
## Python (uv) и API

| Команда | EN | RU | Пример |
| :--- | :--- | :--- | :--- |
| `uv init / add / sync` | Modern Python project & dependency manager | `uv init` создаёт проект, `uv add` мгновенно ставит пакеты в `pyproject.toml`, `uv sync` точно воспроизводит окружение по `uv.lock`. | `uv init my-api && cd my-api ; uv add fastapi uvicorn ; uv sync --frozen` |
| `uv run` | Run script inside project environment | Запускает Python-скрипт или CLI-утилиту автоматически в виртуальном окружении проекта без ручной активации. | `uv run main.py` |
| `uv venv` | Create fast virtual environment | Мгновенно создаёт изолированное виртуальное окружение `.venv` с нужной версией Python. | `uv venv --python 3.12` |
| `python3` | Python 3 Interpreter | Запускает скрипты, однострочники (`-c`) или встроенный локальный HTTP-сервер (`-m http.server`). | `python3 -m http.server 8000` |
| `pytest` | Python Testing Framework | Запускает автотесты (`-v` подробный вывод, `-k` фильтр по названию теста). | `uv run pytest -v` |
| `jq` | Command-line JSON processor | Красиво форматирует и вытаскивает нужные поля из JSON-ответов API прямо в терминале. | `curl -s https://api.github.com/users/octocat \| jq '.login, .public_repos'` |
## QL и PostgreSQL

| Команда | EN | RU | Пример |
| :--- | :--- | :--- | :--- |
| `psql` | PostgreSQL Interactive Terminal | Консольный клиент PostgreSQL (`\l` базы, `\dt` таблицы, `\d table` структура, `\q` выход). | `docker exec -it pg psql -U postgres -d app` |
| `SELECT / WHERE / ORDER BY / LIMIT` | Query, filter, sort & limit rows | Базовый запрос на выборку нужных колонок, фильтрацию, сортировку (`DESC`/`ASC`) и ограничение числа строк. | `SELECT id, email FROM users ; WHERE active = true ; ORDER BY created_at DESC LIMIT 20;` |
| `JOIN` | Combine rows from related tables | Объединяет данные из нескольких таблиц по общему ключу (`INNER JOIN`, `LEFT JOIN`). | `SELECT u.name, o.total ; FROM users u ; JOIN orders o ON u.id = o.user_id;` |
| `GROUP BY / HAVING` | Aggregate data & filter groups | Группирует строки для подсчёта статистики (`COUNT`, `SUM`, `AVG`), а `HAVING` фильтрует уже сгруппированный результат. | `SELECT status, COUNT(*) FROM orders ; GROUP BY status ; HAVING COUNT(*) > 5;` |
| `INSERT / UPDATE / DELETE` | Modify table data (DML) | Добавление новых строк (`INSERT`), обновление (`UPDATE ... WHERE`) и удаление (`DELETE ... WHERE`). Не забывайте `WHERE`! | `UPDATE users SET active = false WHERE id = 42; ; DELETE FROM sessions WHERE expires_at < NOW();` |
| `CREATE / ALTER / INDEX` | Schema & Index management (DDL) | Создание таблиц (`CREATE TABLE`), изменение колонок (`ALTER TABLE`) и ускорение поиска через индексы (`CREATE INDEX`). | `CREATE INDEX idx_orders_user_id ON orders(user_id);` |
| `EXPLAIN ANALYZE` | Inspect real SQL execution plan | Показывает реальный план и время выполнения запроса — главный инструмент поиска медленных SQL-запросов. | `EXPLAIN ANALYZE SELECT * FROM orders WHERE user_id = 42;` |
| `pg_dump / pg_restore` | Backup & Restore PostgreSQL database | `pg_dump` создаёт резервную копию БД; `pg_restore` восстанавливает из дампа (для `.sql` используют `psql < backup.sql`). | `pg_dump -U postgres -Fc app > app.dump ; pg_restore -U postgres -d app app.dump` |
## ⚡ Операторы Bash («Клей»), потоки и спецсимволы

| Команда | EN | RU | Пример |
| :--- | :--- | :--- | :--- |
| `>   >>   <` | Redirect stdout (overwrite / append) & stdin | Перенаправление стандартных потоков: `>` записывает вывод в файл (стирая старое), `>>` дописывает в конец файла, `<` подаёт содержимое файла на вход команде. | `ls -la > files.txt ; echo "done" >> files.txt ; wc -l < files.txt` |
| `2>   2>&1   &>   /dev/null` | Redirect stderr, merge streams & black hole | Управление потоком ошибок: `2>` перенаправляет только ошибки, `2>&1` (или коротко `&>`) объединяет ошибки с обычным выводом, `/dev/null` — «чёрная дыра» для скрытия лишнего вывода. | `find / -name "*.conf" 2> /dev/null ; ./backup.sh > run.log 2>&1` |
| `\|   tee` | Pipe & T-splitter (tee) | Конвейер `\|` передаёт вывод левой команды на вход правой; `tee` одновременно выводит результат на экран и сохраняет в файл (`tee -a` дописывает). | `docker ps \| grep awg ; sudo ufw status \| tee firewall.txt` |
| `&&   \|\|   ;` | Logical AND, OR & Command Separator | Цепочки команд: `&&` выполнит вторую, только если первая успешна; `\|\|` — только если первая упала с ошибкой; `;` — выполнит строго по очереди независимо от ошибок. | `mkdir -p ~/practice && cd ~/practice ; cd ~/test \|\| mkdir ~/test` |
| `&   nohup   bg / fg` | Background execution & job control | Управление фоновыми задачами: `&` запускает команду в фоне, `nohup` не даёт ей упасть при закрытии SSH, `jobs`/`bg`/`fg` показывают и возвращают задачи. | `nohup python3 bot.py > bot.log 2>&1 & ; jobs && fg %1` |
| `~   .   ..   -` | Path shortcuts (home, current, parent, previous) | Сокращения путей: `~` — домашняя папка (`/home/devops`), `.` — текущая папка, `..` — на уровень выше, `cd -` — возврат в предыдущую папку. | `cd ~/practice && ./script.sh ; cd .. && cd -` |
| `*   ?   {a,b}` | Wildcards (globbing) & brace expansion | Маски и генерация имён: `*` — любые символы, `?` — ровно один символ, `{...}` — быстрое создание списков файлов или папок. | `rm -i *.tmp ; mkdir -p lesson-{1..5}` |
| `'...'   "..."   \   $(...)` | Quotes, escape & command substitution | Одинарные `'...'` передают текст буквально; двойные `"..."` раскрывают переменные `$USER` и подстановку `$(команда)`; `\` экранирует спецсимвол или переносит строку. | `echo "Host: $(hostname), User: $USER" ; echo 'Literal $USER'` |
| `xargs` | Build and execute command lines from stdin | Превращает строки из конвейера `\|` в аргументы для следующей команды (незаменим в связке с `find` и `grep`). | `find . -name "*.log" \| xargs rm -f` |
