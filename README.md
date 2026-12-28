<p align="center">
  <img src="assets/icon.png" alt="STORM GAME DICTIONARY" width="128" height="128"/>
</p>

<h1 align="center">STORM GAME DICTIONARY</h1>

<p align="center">
  <img src="https://img.shields.io/badge/%D0%AF%D0%B7%D1%8B%D0%BA-Python-3b82f6?style=for-the-badge&logo=python&logoColor=white" alt="Язык Python"/>
  <img src="https://img.shields.io/badge/%D0%A4%D1%80%D0%B5%D0%B9%D0%BC%D0%B2%D0%BE%D1%80%D0%BA-PyQt6-10b981?style=for-the-badge" alt="Фреймворк PyQt6"/>
  <img src="https://img.shields.io/badge/%D0%9F%D0%BB%D0%B0%D1%82%D1%84%D0%BE%D1%80%D0%BC%D0%B0-Windows-06b6d4?style=for-the-badge" alt="Платформа Windows"/>
  <img src="https://img.shields.io/badge/%D0%A4%D0%BE%D1%80%D0%BC%D0%B0%D1%82%D1%8B-TBL_%2F_ROM-8b5cf6?style=for-the-badge" alt="Форматы TBL / ROM"/>
  <img src="https://img.shields.io/badge/%D0%A2%D0%B5%D0%BC%D1%8B-Storm_Suite-ec4899?style=for-the-badge" alt="Темы Storm Suite"/>
  <img src="https://img.shields.io/badge/%D0%AF%D0%B7%D1%8B%D0%BA%D0%B8_UI-RU_%2F_EN-f59e0b?style=for-the-badge" alt="Языки UI RU / EN"/>
</p>

## Описание

**STORM GAME DICTIONARY** - специализированная десктопная утилита для ромхакинга и локализации игр, предназначенная для создания и редактирования таблиц символов (.tbl), поиска, декодирования и извлечения текста из игровых ROM-файлов. Программа объединяет многовкладочный редактор таблиц с полной историей отмены и повтора действий, генератор стандартной таблицы ASCII (0x20-0xFF) с откатом изменений, инструменты экспорта и импорта скриптов, автоопределение кодировки, встроенный тестер кодирования и декодирования текста, а также поддержку тем оформления Storm Suite и двуязычный интерфейс (Русский / English).


<details>
<summary><strong>Скриншоты интерфейса</strong></summary>

<p align="center">
  <img src="assets/screenshots/game_dictionary_day.png" alt="Интерфейс STORM GAME DICTIONARY - game_dictionary_day" width="900"/>
</p>
<p align="center">
  <img src="assets/screenshots/game_dictionary_midnight.png" alt="Интерфейс STORM GAME DICTIONARY - game_dictionary_midnight" width="900"/>
</p>
<p align="center">
  <img src="assets/screenshots/game_dictionary_settings.png" alt="Интерфейс STORM GAME DICTIONARY - game_dictionary_settings" width="900"/>
</p>

</details>

## Происхождение и форки

Проект создан в рамках экосистемы Storm Suite как специализированный инструмент ромхакинга и подготовки локализаций для работы с таблицами символов (.tbl) и текстовыми ресурсами игровых ROM-образов.

## Описание технологического стека

- **Python**: основной язык реализации логики работы с таблицами символов и ROM-файлами.
- **PyQt6**: графический фреймворк для многовкладочного интерфейса, тем оформления и диалогов.
- **Форматы .tbl и ROM**: поддержка таблиц кодировок (включая стандартный диапазон ASCII 0x20-0xFF) и бинарных игровых образов.
- **Темы Storm Suite**: единая система визуального оформления и переключения локализации (Русский / English).

## Ключевые возможности

- **Редактор таблиц (.tbl)**: создание, редактирование и ведение таблиц соответствия байтов и символов для перевода игр.
- **Система вкладок**: одновременная работа с несколькими файлами таблиц символов в отдельных вкладках.
- **ROM-инструменты**: поиск текста внутри ROM-файлов по активной таблице символов, экспорт и импорт текстовых скриптов, автоопределение кодировки.
- **Продвинутый поиск**: быстрый поиск текстовых фрагментов в ROM-образах с использованием текущей загруженной таблицы.
- **История действий (Undo/Redo)**: полная поддержка отмены и повтора для всех операций редактирования таблиц.
- **Генератор ASCII и откат Back**: автоматическое заполнение стандартной таблицы ASCII (0x20-0xFF) с возможностью мгновенного отката изменений после генерации.
- **Встроенное тестирование текста**: инструмент для моментальной проверки кодирования и декодирования произвольных строк по активной таблице.
- **Локализация и темы оформления**: полностью переведенный интерфейс (Русский / English) и поддержка всех тем оформления из экосистемы Storm Suite.

## Поддерживаемые платформы и форматы

- **Windows**: основной десктопный клиент в формате исполняемого файла `.exe` без необходимости сложной настройки.
- **Кроссплатформенный исходный код**: стек на базе Python и PyQt6 позволяет запускать графический интерфейс в окружениях с поддержкой Qt.

## Установка и запуск

- **Готовый запуск на Windows**: загрузите исполняемый файл формата `STORM_GAME_DICTIONARY_*.exe` из раздела Releases и запустите программу напрямую без дополнительной установки.
- **Запуск из исходного кода**: установите Python и зависимость PyQt6, после чего запустите приложение из корня репозитория.
- **Начало работы**: создайте новую таблицу или сгенерируйте базовую раскладку ASCII (0x20-0xFF), откройте нужный ROM-файл и используйте вкладки для параллельной работы с несколькими таблицами.

## Благодарности

- **Программы и утилиты**: инструментарий Storm Suite для создания таблиц символов и анализа игровых ресурсов.
- **Технологии и библиотеки**: Python, PyQt6 для построения десктопного графического интерфейса с вкладками.
- **Форматы и сервисы**: таблицы символов .tbl, игровые ROM-образы, стандартные таблицы ASCII (0x20-0xFF).
- **Дизайн-система и экосистема**: линейка тем оформления Storm Suite.

## Локализация и описание на 16 языках

<details>
<summary><strong>Deutsch</strong></summary>

<div>

**Spezialisiertes Werkzeug zum Erstellen von Zeichentabellen (.tbl) sowie zum Suchen, Dekodieren und Extrahieren von Text aus Spiel-ROMs.**

- Zeichentabellen-Editor (.tbl) mit Tabs für die gleichzeitige Bearbeitung mehrerer Dateien.
- ROM-Werkzeuge für Textsuche über die aktive Tabelle, Skript-Export/-Import und automatische Kodierungserkennung.
- Vollständige Undo/Redo-Historie, ASCII-Generator (0x20-0xFF) und Back-Funktion zum Zurücksetzen nach der Generierung.
- Integrierter Sofort-Tester für Kodierung/Dekodierung, zweisprachige Oberfläche (RU/EN) und alle Storm-Suite-Themes.

Laden Sie die ausführbare .exe-Datei aus den Releases herunter und starten Sie sie direkt unter Windows.

</div>

</details>

<details>
<summary><strong>English</strong></summary>

<div>

**Specialized utility for creating character tables (.tbl) and searching, decoding, and extracting text from game ROM files.**

- Multi-tab .tbl character table editor with full Undo/Redo history across all operations.
- ROM tools for advanced text search with the active table, script export/import, and encoding auto-detection.
- Standard ASCII table generator (0x20-0xFF) with an instant Back function to revert generated changes.
- Built-in live text encoding/decoding tester, localized English/Russian UI, and full Storm Suite theme support.

Download the .exe release asset from GitHub Releases and launch it directly on Windows.

</div>

</details>

<details>
<summary><strong>Español</strong></summary>

<div>

**Utilidad especializada para crear tablas de caracteres (.tbl) y buscar, decodificar y extraer texto de archivos ROM de videojuegos.**

- Editor de tablas de caracteres (.tbl) con pestanas para trabajar con varios archivos a la vez.
- Herramientas ROM para busqueda avanzada de texto, exportacion/importacion de scripts y autodeteccion de codificacion.
- Historial completo Undo/Redo, generador ASCII estandar (0x20-0xFF) y funcion Back para revertir cambios generados.
- Probador integrado de codificacion/decodificacion instantanea, interfaz en RU/EN y compatibilidad con temas Storm Suite.

Descarga el ejecutable .exe desde Releases y abrelo directamente en Windows.

</div>

</details>

<details>
<summary><strong>Français</strong></summary>

<div>

**Utilitaire specialise pour creer des tables de caracteres (.tbl) et rechercher, decoder et extraire du texte depuis des fichiers ROM de jeux.**

- Editeur de tables de caracteres (.tbl) avec onglets pour travailler simultanement sur plusieurs fichiers.
- Outils ROM pour la recherche de texte via la table active, l'export/import de scripts et la detection automatique d'encodage.
- Historique complet Undo/Redo, generateur ASCII (0x20-0xFF) et fonction Back pour annuler la generation.
- Testeur integre d'encodage/decodage instantane, interface bilingue (RU/EN) et prise en charge des themes Storm Suite.

Telechargez le fichier .exe depuis la section Releases et lancez-le directement sous Windows.

</div>

</details>

<details>
<summary><strong>Italiano</strong></summary>

<div>

**Utility specializzata per creare tabelle di caratteri (.tbl) e cercare, decodificare ed estrarre testo dai file ROM dei giochi.**

- Editor di tabelle caratteri (.tbl) a schede per lavorare su piu file contemporaneamente.
- Strumenti ROM per ricerca avanzata di testo con la tabella attiva, esportazione/importazione script e rilevamento codifica.
- Cronologia completa Undo/Redo, generatore ASCII standard (0x20-0xFF) e funzione Back per annullare la generazione.
- Tester integrato di codifica e decodifica istantanea, interfaccia bilingue (RU/EN) e supporto per i temi Storm Suite.

Scarica il file .exe dalla sezione Releases e avvialo direttamente su Windows.

</div>

</details>

<details>
<summary><strong>Português (Brasil)</strong></summary>

<div>

**Utilitario especializado para criar tabelas de caracteres (.tbl) e buscar, decodificar e extrair texto de arquivos ROM de jogos.**

- Editor de tabelas de caracteres (.tbl) com abas para trabalhar em varios arquivos ao mesmo tempo.
- Ferramentas ROM para busca avancada de texto com a tabela ativa, exportacao/importacao de scripts e autodeteccao de codificacao.
- Historico completo de Undo/Redo, gerador ASCII padrao (0x20-0xFF) e funcao Back para reverter tabelas geradas.
- Testador integrado de codificacao/decodificacao instantanea, interface RU/EN e suporte aos temas do Storm Suite.

Baixe o executavel .exe na pagina Releases e execute-o diretamente no Windows.

</div>

</details>

<details>
<summary><strong>Tiếng Việt</strong></summary>

<div>

**Tien ich chuyen dung de tao bang ky tu (.tbl), tim kiem, giai ma va trich xuat van ban tu tep ROM tro choi.**

- Trinh sua bang ky tu (.tbl) ho tro nhieu tab de lam viec dong thoi voi nhieu tep.
- Cong cu ROM: tim kiem van ban nang cao theo bang dang mo, xuat/nhap script va tu dong nhan dien bang ma.
- Lich su Undo/Redo day du, trinh tao bang ASCII chuan (0x20-0xFF) va nut Back hoan tac sau khi tao.
- Cong cu thu ma hoa/giai ma van ban tuc thi, giao dien song ngu (RU/EN) va ho tro cac chu de Storm Suite.

Tai tep .exe tu muc Releases va chay truc tiep tren Windows ma khong can cai dat.

</div>

</details>

<details>
<summary><strong>Беларуская</strong></summary>

<div>

**Спецыялізаваная ўтыліта для стварэння табліц сімвалаў (.tbl), пошуку, дэкадавання і вымання тэксту з гульнявых ROM-файлаў.**

- Рэдактар табліц сімвалаў (.tbl) з падтрымкай укладак для адначасовай працы з некалькімі файламі.
- Інструменты для ROM: прасунуты пошук тэксту па актыўнай табліцы, экспарт/імпарт скрыптоў і аўтавызначэнне кадыроўкі.
- Поўная гісторыя дзеянняў (Undo/Redo), генератар ASCII (0x20-0xFF) і функцыя адкату Back пасля генерацыі.
- Убудаваны тэстар імгненнага кадавання і дэкадавання тэксту, двухмоўны інтэрфейс (RU/EN) і тэмы Storm Suite.

Спампуйце выканальны файл .exe з раздзела Releases і запусціце праграму на Windows без дадатковай налады.

</div>

</details>

<details>
<summary><strong>Русский</strong></summary>

<div>

**Специализированная утилита для создания таблиц символов (.tbl), поиска, декодирования и извлечения текста из игровых ROM-файлов.**

- Многовкладочный редактор таблиц символов (.tbl) с полной историей Undo/Redo для всех операций.
- ROM-инструменты: продвинутый поиск текста по активной таблице, экспорт/импорт скриптов и автоопределение кодировки.
- Генератор стандартной таблицы ASCII (0x20-0xFF) с функцией Back для отката сгенерированных изменений.
- Встроенный тестер кодирования и декодирования текста, интерфейс RU/EN и поддержка тем Storm Suite.

Скачайте исполняемый файл .exe из раздела Releases и запустите его на Windows без установки.

</div>

</details>

<details>
<summary><strong>Українська</strong></summary>

<div>

**Спеціалізована утиліта для створення таблиць символів (.tbl), пошуку, декодування та витягування тексту з ігрових ROM-файлів.**

- Багатовкладковий редактор таблиць символів (.tbl) з повною історією дій Undo/Redo.
- ROM-інструменти: розширений пошук тексту за активною таблицею, експорт/імпорт скриптів та автовизначення кодування.
- Генератор стандартної таблиці ASCII (0x20-0xFF) з функцією Back для відкату змін після генерації.
- Вбудований тестер миттєвого кодування та декодування тексту, двомовний інтерфейс (RU/EN) та теми Storm Suite.

Завантажте виконуваний файл .exe з розділу Releases і запустіть програму у Windows.

</div>

</details>

<details>
<summary><strong>اردو</strong></summary>

<div dir="rtl">

**گیم ROM فائلوں سے ٹیکسٹ تلاش کرنے، ڈیکوڈ کرنے، نکالنے اور .tbl کریکٹر ٹیبل بنانے کا خصوصی ٹول۔**

- ایک ساتھ کئی .tbl کریکٹر ٹیبل فائلوں پر کام کرنے کے لیے ملٹی ٹیب ایڈیٹر۔
- ROM ٹولز: فعال ٹیبل کے ذریعے ٹیکسٹ سرچ، اسکرپٹ ایکسپورٹ/امپورٹ اور خودکار انکوڈنگ شناخت۔
- مکمل Undo/Redo ہسٹری، معیاری ASCII جنریٹر (0x20-0xFF) اور جنریشن کے بعد Back ریورٹ سہولت۔
- فوری ٹیکسٹ انکوڈنگ/ڈیکوڈنگ ٹیسٹر، دو لسانی انٹرفیس (RU/EN) اور Storm Suite تھیمز کی مکمل سپورٹ۔

Releases سے .exe فائل ڈاؤن لوڈ کریں اور Windows پر براہ راست چلائیں۔

</div>

</details>

<details>
<summary><strong>العربية</strong></summary>

<div dir="rtl">

**أداة متخصصة لإنشاء جداول المحارف (.tbl) والبحث عن النصوص وفك ترميزها واستخراجها من ملفات ROM للألعاب.**

- محرر جداول المحارف (.tbl) مع تبويبات متعددة للعمل المتزامن على عدة ملفات.
- أدوات ROM للبحث عن النصوص وتصدير واستيراد النصوص البرمجية والكشف التلقائي عن الترميز.
- تراجع وإعادة كاملان (Undo/Redo) مع مولد قياسي لجدول ASCII (0x20-0xFF) وزر تراجع سريع.
- أداة مدمجة لاختبار ترميز النصوص وفك تشفيرها فورا مع دعم سمات Storm Suite.

قم بتنزيل ملف التشغيل .exe من صفحة Releases وشغله مباشرة على نظام Windows.

</div>

</details>

<details>
<summary><strong>हिन्दी</strong></summary>

<div>

**गेम ROM फाइलों से टेक्स्ट खोजने, डिकोड करने, निकालने और .tbl कैरेक्टर टेबल बनाने की विशेष यूटिलिटी।**

- एक साथ कई .tbl कैरेक्टर टेबल पर काम करने के लिए मल्टी-टैब एडिटर।
- ROM टूल्स: सक्रिय टेबल से टेक्स्ट खोज, स्क्रिप्ट एक्सपोर्ट/इम्पोर्ट और ऑटो एनकोडिंग डिटेक्शन।
- पूर्ण Undo/Redo हिस्ट्री, स्टैंडर्ड ASCII जनरेटर (0x20-0xFF) और जनरेशन के बाद Back रिवर्ट विकल्प।
- तुरंत टेक्स्ट एनकोडिंग/डिकोडिंग टेस्टर, RU/EN इंटरफेस और सभी Storm Suite थीम्स का सपोर्ट।

Releases से .exe फाइल डाउनलोड करें और Windows पर सीधे चलाएं।

</div>

</details>

<details>
<summary><strong>বাংলা</strong></summary>

<div>

**গেম ROM ফাইল থেকে টেক্সট খোঁজা, ডিকোড ও এক্সট্র্যাক্ট করা এবং .tbl ক্যারেক্টার টেবিল তৈরির বিশেষায়িত টুল।**

- একাধিক ট্যাবের মাধ্যমে একসাথে একাধিক .tbl অক্ষর সারণি তৈরি ও সম্পাদনার সুবিধা।
- ROM টুলস: সক্রিয় টেবিল ব্যবহার করে টেক্সট অনুসন্ধান, স্ক্রিপ্ট এক্সপোর্ট/ইম্পোর্ট এবং অটো-এনকোডিং শনাক্তকরণ।
- সম্পূর্ণ Undo/Redo ইতিহাস, স্ট্যান্ডার্ড ASCII জেনারেটর (0x20-0xFF) এবং জেনারেশনের পর Back রিভার্ট সুবিধা।
- তাৎক্ষণিক টেক্সট এনকোডিং/ডিকোডিং টেস্টার, দ্বিভাষিক ইন্টারফেস (RU/EN) এবং Storm Suite থিম সমর্থন।

Releases পেজ থেকে .exe ফাইলটি ডাউনলোড করে সরাসরি Windows-এ চালু করুন।

</div>

</details>

<details>
<summary><strong>日本語</strong></summary>

<div>

**ゲームROMファイルからのテキスト検索・デコード・抽出および文字テーブル(.tbl)作成のための専用ユーティリティ。**

- 複数ファイルを同時に扱えるタブ対応の .tbl 文字テーブルエディタ。
- アクティブなテーブルを使ったROM内テキスト検索、スクリプト入出力、文字コード自動判定。
- 全操作のUndo/Redo履歴、標準ASCIIテーブル生成 (0x20-0xFF)、生成直後のBack復元機能。
- 即時エンコード/デコード確認テスター、日英ではなく露英(RU/EN)UI切り替え、Storm Suiteテーマ対応。

Releasesページから .exe ファイルを取得し、Windows上でそのまま起動してください。

</div>

</details>

<details>
<summary><strong>简体中文</strong></summary>

<div>

**用于创建字符表 (.tbl) 以及在游戏 ROM 文件中搜索、解码和提取文本的专用工具。**

- 支持多标签页的 .tbl 字符表编辑器，可同时处理多个表格文件。
- ROM 工具集：基于当前字符表的文本高级搜索、脚本导入导出以及编码自动检测。
- 完整的撤销/重做 (Undo/Redo) 历史记录、标准 ASCII 表生成器 (0x20-0xFF) 与生成后 Back 回退功能。
- 内置即时文本编解码测试器、俄英双语 (RU/EN) 界面以及对 Storm Suite 主题的支持。

从 Releases 页面下载 .exe 可执行文件并在 Windows 上直接运行。

</div>

</details>
