# typst-poly-templates

![Typst](https://img.shields.io/badge/Typst-0.15%2B-239DAD)
![License](https://img.shields.io/badge/license-MIT-blue)
![Claude Code](https://img.shields.io/badge/Claude%20Code-ready-D97757)

Шаблоны на Typst для отчётов по лабораторным и курсовым работам СПбПУ.

Оформление сделано по [регламенту университета](https://www.spbstu.ru/upload/dmo/course-regulations.pdf) (Приказ от 24.05.2018 № 1126): поля, полуторный интервал, Times New Roman 14 pt, абзацный отступ 1,25 см, сквозная нумерация страниц с непронумерованного титульного листа, нумерация заголовков и подписей к рисункам/таблицам/листингам. Титульный лист собирается автоматически из параметров — заполняете ФИО, группу, дисциплину и руководителя, всё остальное шаблон расставляет сам.

Шаблонов два:

- `templates/lab_work.typ` — лабораторная или практическая работа: титульный лист и текст, без содержания.
- `templates/course_work.typ` — курсовая работа или проект: титульный лист, содержание, разделы с новой страницы, список литературы, приложения.

## Документация

- [docs/lab_work.md](docs/lab_work.md) — параметры `conf`, функции `fig`, `tbl`, `listing`, `b` и примеры их использования.
- [docs/course_work.md](docs/course_work.md) — то же для курсовой работы плюс содержание, библиография и приложения.
- [docs/regulations.md](docs/regulations.md) — выжимка из регламента, если нужно свериться с первоисточником требований.

## Примеры

В `docs/examples/` лежат два готовых документа, с которых удобно подсматривать разметку:

- [sentiment_analysis_lab_work.typ](docs/examples/sentiment_analysis_lab_work.typ)
- [sentiment_analysis_course_work.typ](docs/examples/sentiment_analysis_course_work.typ) вместе с [библиографией](docs/examples/sentiment_analysis_course_work_refs.bib)

## С чего начать

1. Склонируйте репозиторий:

   ```
   git clone https://github.com/zavu1on/typst-poly-templates.git
   cd typst-poly-templates
   ```

2. Положите шрифты Times New Roman (`times.ttf`, `timesbd.ttf`, `timesi.ttf`, `timesbi.ttf`) в `assets/fonts/Times New Roman/`. В репозитории их нет — шрифт проприетарный, распространять его нельзя. На Windows файлы лежат в `C:\Windows\Fonts`, на Linux ставятся пакетом `ttf-mscorefonts-installer`. New Computer Modern для формул и кода уже в `assets/fonts/`.

3. Откройте `main.typ` и подключите нужный шаблон. По умолчанию там лабораторная работа:

   ```typst
   #import "templates/lab_work.typ": b, conf, fig, listing, tbl
   ```

   Для курсовой поменяйте импорт на `templates/course_work.typ` и уберите параметр `work-number` — у курсовой его нет.

4. Замените тестовые данные в `conf.with(...)` на свои и пишите текст. Внизу `main.typ` оставлен короткий список того, что нужно сделать в первую очередь.

5. Соберите PDF:

   ```
   typst compile --font-path assets/fonts main.typ
   ```

## Редактор

Рекомендую VS Code с расширением [Tinymist](https://marketplace.visualstudio.com/items?itemName=myriad-dreamin.tinymist): подсветка, автодополнение, переход к определению и предпросмотр PDF рядом с текстом, который обновляется на лету. Расширение уже прописано в рекомендациях воркспейса, а пути к шрифтам заданы в `.vscode/settings.json`, так что после клонирования всё заводится без настройки — VS Code сам предложит поставить Tinymist при открытии папки.

## Работа с Claude Code

Если пишете отчёт вместе с ИИ-агентом, в корне лежит `CLAUDE.md` — системный промт, который [Claude Code](https://claude.com/claude-code) подхватывает автоматически. В нём описана роль помощника, правила разметки (рисунки только через `fig()`, ссылки через `@label` и так далее), ссылки на документацию шаблонов и на два установленных скилла в `.claude/skills/` — `typst` для общей работы с Typst и `typst-paper` для правки готовых документов.

Промт намеренно короткий, чтобы его было легко расширить. В конце файла есть секция «Ваши дополнения» — допишите туда тему работы, дисциплину, требования руководителя, структуру разделов, терминологию. Чем конкретнее контекст, тем меньше придётся переписывать за агентом.

## Лицензия

[MIT](LICENSE). Шрифты в `assets/fonts/` распространяются по своим лицензиям: New Computer Modern — под OFL, Times New Roman в репозиторий не входит.
