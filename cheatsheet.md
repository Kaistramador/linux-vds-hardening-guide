### `man / --help`
- **EN:** Manual / Help
- **RU:** Встроенная документация и быстрая справка по флагам любой команды Linux.
- **Пример:** `man tar  # или tar --help`
## ⚡ Операторы Bash («Клей»), потоки и спецсимволы

| Команда | EN | RU | Пример |
| :--- | :--- | :--- | :--- |
| `>   >>   <` | Redirect stdout (overwrite / append) & stdin | Перенаправление стандартных потоков: `>` записывает вывод в файл (стирая старое), `>>` дописывает в конец файла, `<` подаёт содержимое файла на вход команде. | `ls -la > files.txt ; echo "done" >> files.txt ; wc -l < files.txt` |
| `2>   2>&1   &>   /dev/null` | Redirect stderr, merge streams & black hole | Управление потоком ошибок: `2>` перенаправляет только ошибки, `2>&1` (или коротко `&>`) объединяет ошибки с обычным выводом, `/dev/null` — «чёрная дыра» для скрытия лишнего вывода. | `find / -name "*.conf" 2> /dev/null ; ./backup.sh > run.log 2>&1` |
| `\|   tee` | Pipe & T-splitter (tee) | Конвейер `\|` передаёт вывод левой команды на вход правой; `tee` одновременно выводит результат на экран и сохраняет в файл (`tee -a` дописывает). | `docker ps \| grep awg ; sudo ufw status \| tee firewall.txt` |
| `&&   \|\|   ;` | Logical AND, OR & Command Separator | Цепочки команд: `&&` выполнит вторую, только если первая успешна; `\|\|` — только если первая упала с ошибкой; `;` — выполнит строго по очереди независимо от ошибок. | `mkdir -p ~/practice && cd ~/practice ; cd ~/test \|\| mkdir ~/test` |
| `~   .   ..   -` | Path shortcuts (home, current, parent, previous) | Сокращения путей: `~` — домашняя папка (`/home/devops`), `.` — текущая папка, `..` — на уровень выше, `cd -` — возврат в предыдущую папку. | `cd ~/practice && ./script.sh ; cd .. && cd -` |
| `*   ?   {a,b}` | Wildcards (globbing) & brace expansion | Маски и генерация имён: `*` — любые символы, `?` — ровно один символ, `{...}` — быстрое создание списков файлов или папок. | `rm -i *.tmp ; mkdir -p lesson-{1..5}` |
| `xargs` | Build and execute command lines from stdin | Превращает строки из конвейера `\|` в аргументы для следующей команды (незаменим в связке с `find` и `grep`). | `find . -name "*.log" \| xargs rm -f` |
### `pwd`
- **EN:** Print Working Directory
- **RU:** Показать текущую директорию — выводит полный путь папки, в которой ты сейчас находишься.
- **Пример:** `pwd  # /home/devops/practice`
### `cd`
- **EN:** Change Directory
- **RU:** Сменить директорию (cd ~ домой, cd .. на уровень выше, cd - вернуться в прошлую папку).
- **Пример:** `cd ~/practice && cd ..`
