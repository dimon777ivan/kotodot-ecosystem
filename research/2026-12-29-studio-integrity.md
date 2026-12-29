# KotoDot Studio: measuring memory use in file verification | KotoDot Studio: расход памяти при проверке файлов

**2026-12-29 • KotoDot Ecosystem Laboratory • Exploratory research note, not peer reviewed / Экспериментальная исследовательская заметка, без научного рецензирования**

## English

**Question.** How much memory can a lightweight file verification workflow save compared with reading an entire file into memory? Existing tools, including GNU Coreutils and Python hashlib, already provide mature SHA-256 implementations. We are not proposing a new cryptographic algorithm.

**Experiment.** The KotoDot Studio prototype was tested on synthetic files of 1, 16 and 64 MiB on one cloud Linux/AMD EPYC machine. We compared it with whole-file Python hashing, GNU sha256sum and standard Python file_digest, with three separate invocations per method/size in the expanded run.

**Result.** All 36 expanded benchmark invocations matched the expected SHA-256, and 14 functional tests passed. At 64 MiB, the prototype's median observed peak RSS was about 15.9 MiB versus 73.5 MiB for whole-file hashing (roughly 78% lower). GNU and standard Python streaming also showed low observed memory usage; GNU was faster at every size. This is evidence for bounded streaming rather than an advantage over established tools.

**Limitations.** Small cloud experiment, warm cache, synthetic data and process-startup effects. Peak RSS can include inherited memory and excludes much kernel caching. No physical old-laptop validation yet; no security, speed or authenticity guarantee. The contribution under development is an accessible bilingual verification workflow, not a discovery of a new hash.

## Русский

**Вопрос.** Сколько памяти позволяет сэкономить лёгкая проверка файлов в сравнении с чтением файла целиком? GNU Coreutils и Python hashlib уже предлагают зрелые реализации SHA-256. Мы не разрабатываем новый криптографический алгоритм.

**Эксперимент.** Прототип KotoDot Studio проверял синтетические файлы 1, 16 и 64 МиБ на одной облачной машине Linux/AMD EPYC. Сравнили его с вычислением суммы через чтение всего файла на Python, GNU sha256sum и стандартным Python file_digest. В расширенном эксперименте было три отдельных запуска каждого метода на каждом размере.

**Результат.** Все 36 запусков расширенного эксперимента совпали с эталонным SHA-256, 14 функциональных тестов пройдены. На файле 64 МиБ медиана наблюдаемого пикового расхода RAM прототипа составила около 15,9 МиБ против 73,5 МиБ у чтения файла целиком (примерно на 78% меньше). GNU и стандартная потоковая реализация Python тоже показали низкое наблюдаемое потребление памяти; GNU быстрее на каждом размере. Результат подтверждает пользу потокового подхода относительно чтения файла целиком, не превосходство над существующими инструментами.

**Ограничения.** Малый эксперимент в облаке, прогретый кеш, синтетические файлы, влияние запуска процесса. Измеренный RSS может включать унаследованную память и не включает значимую часть кеша ядра. Это ещё не испытание на старом ноутбуке, не гарантия защиты, скорости или подлинности. Наш разрабатываемый продукт — доступный пользователю двуязычный процесс проверки, а не новый алгоритм хеширования.

## References / Источники

- [GNU Coreutils manual (SHA-2)](https://www.gnu.org/software/coreutils/manual/coreutils.pdf#page=56)
- [Python hashlib documentation](https://docs.python.org/3.12/library/hashlib.html)
- [Python resource documentation](https://docs.python.org/3.12/library/resource.html)

AI-assisted research, measured tests. / Исследование с помощью ИИ, результаты получены измерениями.

[Project website / Сайт проекта](https://kotodot-ecosystem.springbarn11.chatgpt.site)
