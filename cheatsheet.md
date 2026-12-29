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
## ⌨️ Горячие клавиши Shell, Терминала и редакторов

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
