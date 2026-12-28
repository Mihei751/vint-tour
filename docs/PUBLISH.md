# Выложено · ВИНТ 1.6.11 на mihei751.github.io

Сайт <https://mihei751.github.io/vint-tour/> обновлён 28.12.2026 с версии 1.6.10
(коммит `c2c9273`) до 1.6.11: у тура появилась подпись автора. Выкладка — один
коммит в `main` репозитория Mihei751/vint-tour; Pages собрал сайт за минуту,
проверка ниже пройдена на живой выдаче. Для отката — вернуться на `c2c9273`.

| Что | Значение |
|---|---|
| Коммит 1.6.11 | `127f76f` |
| Откат | `c2c9273` (1.6.10) |
| `index.html` на сайте | 2 417 195 Б, sha256 `0036ff0473d5d6e97b0f22dc3e3df02b05d768861c366c03b9acaf34532eb966` |
| Автономная сборка | 36 152 521 Б, sha256 `0dfb9136df1f6575435fa1bb806526382789b31960494e7e4096c8752c09d958` |
| Манифест сайта | `docs/site-lite-1.6.11.sha256`, 175 файлов |

## Что вошло

- **Подпись автора.** Идея, съёмка и код — **Pakulov.M**, Pakulov.m@gmail.com.
  Пять независимых слоёв: `meta author/contact`, `link rel=author`; schema.org
  `CreativeWork` с `author`, `creator`, `copyrightHolder`, `copyrightNotice`;
  видимая подпись `#credit` в шапке (11 px, прозрачность 0.52) и `.dock-credit`
  в меню клуба; комментарий в разметке; скрипт `#author-guard`, который
  возвращает подпись и метаданные, если их вырезали на ходу.
- **Шестой слой — сборка.** `author.py` держит имя, почту и все блоки;
  `build.py` зовёт `author.ensure(html)` и вставляет блоки обратно, если шаблон
  их потерял, а после проверки падает, если имя не встало. `python3 author.py`
  перекладывает блоки в шаблон из тех же констант.
- **Починка разговора с администратором.** Подпись в меню была `<p>`, а код писал
  строку диалога через `$('p')` — первый абзац документа. Текст администратора
  уходил в подпись, панель оставалась пустой. Теперь подпись — `<div>`, а
  глобальные выборки заменены на точечные (`box.querySelector('p')`,
  `sec.querySelector('nav')`, `sec.querySelector('div')`). Это же убирает
  будущие поломки: раньше любая новая строка разметки ломала переходы по панораме.
- **Заглушка DOM в `test.py`** теперь возвращает один и тот же дочерний узел из
  `querySelector`, а не новый пустой объект.
- Новые файлы: `author.py`, `test_attribution.py`, `NOTICE`,
  `docs/ATTRIBUTION.md`, `docs/VISUAL-1.6.11.md`, два кадра подписи.

## Как проверялось

Локально — двадцать четыре файла, все `exit=0`: `test.py`, `test_sports.py`,
`test_club.py`, `test_visual.py`, `test_mirrors.py`, `test_official.py`,
`test_pano.py`, `test_air.py`, `test_spa.py`, `test_spa_price.py`, `test_lite.py`,
`test_model_cache.py`, `test_table.py`, `test_hoop.py`, `test_doc.py`,
`test_pano_web.py`, `test_pano_webkit.py`, `test_pano_pick.py`, `test_host3d.py`,
`test_mobile.py`, `test_arena_audio.py`, `test_menu.py`, `test_back.py`,
`test_attribution.py`.

`test_attribution.py` (headless Chrome): подпись в шапке 11 px при прозрачности
0.52, в меню — имя и почта; на 390 px — 10 px; кнопки не перекрыты; после
удаления подписи, метаданных и schema.org из живой страницы всё возвращается за
секунду, без дублей. Статически: сборка из оголённого шаблона возвращает все
четыре блока, повторный `ensure` ничего не меняет, чужой каркас страницы не
ломается.

## Если нужно обновить снова

```sh
cd "/Users/mihailpakulov/Documents/Винт модель/VINT-Tour"
python3 author.py                                 # блоки подписи в шаблоне
python3 build.py --lite && python3 build.py       # сборки
python3 test_attribution.py && python3 test_lite.py
shasum -a 256 index.html site-lite/index.html
```

Манифест: `cd site-lite && find . -type f | sed 's|^\./||' | sort | xargs shasum -a 256 > ../docs/site-lite-<версия>.sha256`.
Копировать в клон репозитория `site-lite/*` (не только `index.html`), затем
`docs/`, `README.md`, `NOTICE`; закоммитить, дождаться Pages и сверить выдачу:

```sh
curl -fsSL --compressed 'https://mihei751.github.io/vint-tour/index.html?v=1.6.11' | shasum -a 256
```
