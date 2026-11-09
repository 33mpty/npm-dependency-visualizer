# Визуализатор npm-зависимостей

Практическая работа № 2 по конфигурационному управлению, вариант 3, страницы 14–16 методички. Программа читает CSV, получает метаданные через HTTP и строит граф версий npm-пакетов. Для учебных графов интернет не нужен.

Исходный код расположен в `src/depviz/`.

## Запуск

Распакуйте архив и откройте терминал в каталоге `npm-dependency-visualizer`. Нужен Python 3.9 или новее. Для SVG установите [Graphviz](https://graphviz.org/download/) и проверьте, что команда `dot -V` доступна из терминала. Пакеты Python устанавливать не требуется. Node.js и npm нужны только для независимого сравнения.

macOS и Linux:

```sh
./run.sh --config examples/cycle.csv --open
```

Windows PowerShell:

```powershell
.\run.bat --config examples/cycle.csv --open
```

`--open` показывает SVG в браузере. Без флага программа сохраняет изображение и печатает путь к нему. Для работы без Graphviz используйте `--dot-only`. Файлы создаются в `out/`, каталог можно сменить через `--output-dir`. При повторном построении графа для того же пакета и версии в том же каталоге файлы перезаписываются. Запуск без аргументов строит граф `is-odd@3.0.1` из реестра.

## Формат CSV

Кодировка UTF-8 (допускается BOM), разделитель запятая. Первая строка `key,value`. Каждый ключ указывается ровно один раз.

| Ключ | Значение |
| --- | --- |
| `package` | Имя npm-пакета, в том числе `@scope/name`. В тестовом режиме имя состоит из заглавных латинских букв |
| `repository` | Базовый URL npm Registry или путь к JSON. Относительный путь считается от каталога CSV |
| `test_mode` | `true` для JSON, `false` для реестра |
| `version` | Точная версия SemVer, например `3.0.1` |
| `ascii_tree` | `true` для печати дерева на этапе 5, `false` для вывода только путей к файлам |

Пример тестового репозитория `{"version":"1.0.0","packages":{"A":["B"],"B":[]}}`. Все его пакеты используют одну указанную версию. Каждая вершина, на которую есть ссылка, должна присутствовать в `packages`.

При неверном CSV, недоступном файле, ошибке реестра или отсутствии версии программа пишет причину в stderr и возвращает код 2. Команда `./run.sh errors` запускает пять готовых CSV из `examples/invalid/`. Автотест проверяет код выхода и имя поля в каждой диагностике.

## Что объяснить на защите

- В `registry.py` стандартный `urllib` получает JSON с метаданными пакета. Для точной версии читается `versions[version].dependencies`. Для транзитивных рёбер `semver.py` выбирает наибольшую опубликованную версию, подходящую под диапазон. Кэш хранит один ответ на имя пакета за запуск.
- В `graph.py` вершина является парой `(имя, версия)`. BFS берёт вершины из начала очереди `deque`. Множество `seen` пополняется при постановке в очередь. Поэтому каждая вершина обрабатывается один раз, а все рёбра сохраняются. Для обнаружения цикла программа удаляет вершины с нулевой входящей степенью. Если часть вершин остаётся, в графе есть цикл.
- Для обратных зависимостей рёбра инвертируются. На первом шаге получаем непосредственных родителей, а `--transitive` запускает тот же BFS по перевёрнутым рёбрам. В JSON поиск идёт по всему тестовому репозиторию, поэтому находится E, недостижимый из A. В реальном режиме область поиска ограничена графом, построенным от корня из CSV. Можно указать имя или конкретную версию в виде `--target name@version`.
- `visualize.py` описывает вершины и рёбра на языке DOT. Внешняя программа `dot` рисует SVG. ASCII-дерево формируется с помощью стека.

## Сравнение с npm

```sh
python3 -m scripts.compare_npm
```

В Windows используйте `py -3 -m scripts.compare_npm`. Скрипт ставит каждый пример в отдельный временный каталог с `--ignore-scripts` и сравнивает множества вершин и рёбер с `npm ls --all --json`. Для сравнения npm запускается с исключением dev, optional и peer-зависимостей.

| Пакет | Вершины Python / npm | Рёбра Python / npm |
| --- | --- | --- |
| `is-odd@3.0.1` | 2 / 2 | 1 / 1 |
| `is-even@1.0.0` | 5 / 5 | 4 / 4 |
| `escape-string-regexp@5.0.0` | 1 / 1 | 0 / 0 |

При проверке совпали и количества, и сами пары `имя@версия` и рёбра. Отчёт сравнения с npm 10.8.2 сохранён в `examples/verified/npm-comparison.txt`.

Граф описывает объявленные зависимости из поля `dependencies`. Поддерживаются точные версии, теги реестра и обычные диапазоны SemVer (`^`, `~`, `x`, `*`, сравнения, интервалы с дефисом и `||`). Git/URL, локальные пакеты и npm-алиасы завершаются диагностикой при разрешении. При сравнении других пакетов на результат могут влиять правила установки npm, lock-файл, платформенные ограничения и необязательные или peer-зависимости. Если имя объявлено одновременно в `dependencies` и `optionalDependencies`, npm может использовать значение из второго поля. Реестр меняется со временем, поэтому версии транзитивных пакетов при повторном запуске могут отличаться.

## Тесты и история

```sh
python3 -m unittest discover -s tests -v
git log --oneline --reverse
```

В Windows замените `python3` на `py -3`. Тесты работают без интернета. Тест SVG пропускается при отсутствии `dot`. В истории Git есть отдельные коммиты для каждого из пяти этапов.

## Команды запуска и проверок

На каждом историческом коммите `./run.sh demo` показывает соответствующий
этап. `./run.sh errors` проверяет пять готовых CSV с ошибками из
`examples/invalid/`. На финальном коммите также доступны:

- `./run.sh compare` для сравнения трёх графов с npm.
- `./run.sh test` для запуска автотестов.
- `./run.sh view` для просмотра уже созданных SVG через порт 8000.
  В браузерном Codespaces откройте этот порт через панель Ports.

## Текущий исторический этап

Этот коммит реализует этап 5.

## Защита по этапам

Все команды выполняются в корне проекта. На macOS и Linux используется
python3. На Windows замените python3 на py -3 в прямых Python-командах.
Скрипт run.sh предназначен для macOS, Linux и Codespaces.

Для загрузки проекта вместе с историей:

```sh
git clone https://github.com/33mpty/npm-dependency-visualizer.git
cd npm-dependency-visualizer
git log --oneline --reverse main
```

На уже открытой копии повторно клонировать проект не требуется.
Команды переключения используют положение коммита в истории main.

| Этап | Переключение | Основной показ |
| --- | --- | --- |
| 1 | `git switch --detach main~4` | Пять полей CSV и ошибки |
| 2 | `git switch --detach main~3` | Зависимости точной версии |
| 3 | `git switch --detach main~2` | BFS, цикл, общая вершина |
| 4 | `git switch --detach main~1` | Прямой и транзитивный обратный поиск |
| 5 | `git switch main` | DOT, SVG, ASCII и сравнение с npm |

После демонстрации этапа можно переключиться сразу на следующий.
Сообщение detached HEAD означает просмотр выбранного коммита.
Для возврата к полной программе выполните `git switch main`.

### Этап 1. Конфигурация и ошибки

```sh
git switch --detach main~4
./run.sh demo
./run.sh errors
./run.sh test
python3 -m src.depviz --config missing.csv
```

demo выводит пять настроек из CSV. errors запускает пять готовых
конфигураций из examples/invalid и проверяет код завершения 2 для каждой.
Последняя команда отдельно показывает ошибку отсутствующего файла.
Откройте CSV и соответствующую диагностике ошибочную копию.

В config.py покажите read_csv_fields, read_boolean, read_repository
и read_config. Объясните проверку заголовка, ключей, логических полей,
имени, точной версии и адреса репозитория.

### Этап 2. Прямые зависимости

```sh
git switch --detach main~3
./run.sh demo
python3 -m src.depviz --stage 2 --config examples/escape-string-regexp.csv
./run.sh test
```

Нужен интернет. Для is-odd@3.0.1 ожидается is-number с диапазоном ^6.0.0.
Для escape-string-regexp@5.0.0 зависимостей нет.
В registry.py покажите HTTP-запрос urllib и выбор
versions[version].dependencies. Обработка данных выполняется своим кодом.

### Этап 3. BFS без рекурсии

```sh
git switch --detach main~2
./run.sh demo
python3 -m src.depviz --stage 3 --config examples/is-even.csv
./run.sh test
```

demo последовательно запускает cycle, diamond и isolated.
В cycle сохраняется ребро C → A, обход завершается и сообщает о цикле.
В diamond общая вершина D не считается циклом. В isolated только A.
Последний сетевой пример показывает транзитивные зависимости npm-пакета.

В graph.py покажите breadth_first, очередь deque, множество seen,
build_graph и has_cycle. В semver.py покажите max_satisfying.
Вершина хранится парой (имя, версия), seen пополняется при постановке
в очередь. Все рёбра сохраняются, каждая вершина обрабатывается один раз.

### Этап 4. Обратные зависимости

```sh
git switch --detach main~1
./run.sh demo
./run.sh test
```

В diamond у D прямые родители B, C, E. Транзитивно добавляется A.
В cycle у A прямой родитель C, транзитивно добавляется B.
В isolated у A родителей нет.

Для ручного выбора цели:

```sh
python3 -m src.depviz --stage 4 --config examples/diamond.csv --target D --transitive
```

В reverse_dependencies покажите инверсию рёбер и вызов breadth_first.
В тестовом режиме область поиска охватывает весь JSON, включая E.
В режиме npm поиск ограничен графом выбранного корневого пакета.

### Этап 5. Визуализация

```sh
git switch main
dot -V
./run.sh demo
python3 -m src.depviz --config examples/cycle.csv
python3 -m src.depviz --config examples/diamond.csv
./run.sh compare
./run.sh test
```

demo строит DOT и SVG для is-even, is-odd и escape-string-regexp.
Откройте все три SVG из out и один файл DOT.
Для локального открытия в браузере:

```sh
python3 -m src.depviz --config examples/is-odd.csv --open
```

ASCII отмечает возврат к предку как [cycle], общую вершину как [seen].
Для демонстрации отключения ASCII создайте копию examples/is-odd.csv
в out/no-ascii.csv, поменяйте ascii_tree на false и выполните:

```sh
python3 -m src.depviz --config out/no-ascii.csv
```

Сравнение требует Node.js, npm и интернета. Скрипт сравнивает множества
вершин и рёбер с npm ls --all --json. Установка примеров выполняется
во временных каталогах с отключёнными скриптами пакетов.
Основная программа получает метаданные HTTP-запросами.

В visualize.py покажите to_dot, ascii_lines и render_graph.
Graphviz запускается внешней командой dot. Текст DOT задаёт рёбра,
а SVG представляет готовое изображение.

### Подготовка компьютера и Codespaces

Для основного приложения нужен Python 3.9 или новее.
Python-пакеты устанавливать не требуется. На пятом этапе нужен Graphviz,
для независимого сравнения дополнительно нужны Node.js и npm.
Проверьте python3 --version, dot -V и npm --version.

На Mac с Homebrew Graphviz устанавливается командой:

```sh
brew install graphviz
```

На Windows установите Graphviz с https://graphviz.org/download/
и проверьте dot -V в новом терминале. Прямые команды Python запускайте
через py -3 вместо python3.

В GitHub откройте Code → Codespaces → Create codespace on main.
После открытия терминала при отсутствии Graphviz выполните:

```sh
sudo apt-get update
sudo apt-get install -y graphviz
```

Для просмотра SVG на пятом этапе:

```sh
./run.sh view
```

Откройте порт 8000 через вкладку Ports и выберите изображение.
Сервер останавливается через Ctrl+C. Примеры и тесты с JSON работают
без интернета. Реестр и сравнение с npm требуют сети.

## Прямые команды Python для защиты

Команды выполняются в корне проекта. Выберите коммит нужного этапа
через git log --oneline --reverse origin/main и git switch --detach ХЕШ.
На первом этапе параметр --stage ещё отсутствует.

### Этап 1 — настройки CSV

```sh
python3 -m src.depviz --config examples/is-odd.csv
python3 -m src.depviz --config missing.csv
python3 -m src.depviz --config examples/invalid/1-package.csv
python3 -m src.depviz --config examples/invalid/2-repository.csv
python3 -m src.depviz --config examples/invalid/3-test_mode.csv
python3 -m src.depviz --config examples/invalid/4-version.csv
python3 -m src.depviz --config examples/invalid/5-ascii_tree.csv
```

Первый запуск выводит пять настроек. Остальные команды намеренно
показывают ошибки и завершаются с кодом 2. Сразу после ошибочного запуска
на Mac или в Codespaces выполните echo $? для проверки кода завершения.

### Этап 2 — прямые зависимости версии

```sh
python3 -m src.depviz --stage 2 --config examples/is-odd.csv
python3 -m src.depviz --stage 2 --config examples/escape-string-regexp.csv
```

Первый пакет зависит от is-number с диапазоном ^6.0.0,
у второго зависимостей нет. Для обоих запросов нужен интернет.

### Этап 3 — BFS и циклы

```sh
python3 -m src.depviz --stage 3 --config examples/cycle.csv
python3 -m src.depviz --stage 3 --config examples/diamond.csv
python3 -m src.depviz --stage 3 --config examples/isolated.csv
python3 -m src.depviz --stage 3 --config examples/is-even.csv
```

Первые три команды показывают цикл, общую вершину без цикла и одиночный
пакет. Последняя получает транзитивный граф через настоящий npm Registry.

### Этап 4 — обратные зависимости

```sh
python3 -m src.depviz --stage 4 --config examples/diamond.csv --target D
python3 -m src.depviz --stage 4 --config examples/diamond.csv --target D --transitive
python3 -m src.depviz --stage 4 --config examples/cycle.csv --target A --transitive
python3 -m src.depviz --stage 4 --config examples/isolated.csv --target A
```

У D прямые родители B, C, E; с --transitive добавляется A.
В цикле у A прямой родитель C и косвенный B. У одиночного A родителей нет.

### Этап 5 — DOT, SVG и ASCII

```sh
python3 -m src.depviz --stage 5 --config examples/is-odd.csv
python3 -m src.depviz --stage 5 --config examples/is-even.csv
python3 -m src.depviz --stage 5 --config examples/escape-string-regexp.csv
python3 -m src.depviz --config examples/cycle.csv
python3 -m src.depviz --config examples/diamond.csv
```

Для сохранения SVG нужен Graphviz. На локальном компьютере добавить
--open можно так:

```sh
python3 -m src.depviz --config examples/is-odd.csv --open
```

Без Graphviz доступны DOT и ASCII:

```sh
python3 -m src.depviz --config examples/cycle.csv --dot-only
```

Сравнение с npm и просмотр изображений в Codespaces:

```sh
python3 -m scripts.compare_npm
python3 -m http.server 8000 --bind 127.0.0.1 --directory out
```

Откройте порт 8000 через Ports. Сервер останавливается через Ctrl+C.

### Тесты текущего этапа

Команда доступна на каждом коммите:

```sh
python3 -m unittest discover -s tests -v
```
