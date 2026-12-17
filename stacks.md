# Стеки, в которых работал

[← на главную](README.md)

**Языки:** C# (WPF, WinForms, ASP.NET), C++, Python, PHP, Node.js, TypeScript, Java.
**Стек платформы:** Selenium, CEF / CefSharp, MS Office Interop, Emgu CV (OpenCV), Tesseract, Telerik, MongoDB, MS SQL, DuckDB, Electron, SQLite / FTS4, TipTap, Monaco, React, three.js (WebGL), Tailwind CSS, Capacitor.
**Инструменты:** Visual Studio, VS Code, Git, GitLab, LinqPad, DBeaver, InnoSetup, Postman, Vite, Playwright.
**Системы, с которыми делал интеграции:** Confluence, Jira, Bitrix24, Telegram.
**ИИ-часть:** LLM (в том числе локально), RAG, агентные схемы; Cursor, Claude Code, Qoder, LM Studio.

### Где что применялось

**C#, WPF, WinForms** — кейсы 2 и 5. **Скрипты C#, PHP, Python, Node.js** — кейс 1. **Selenium, CEF / CefSharp, MS Office Interop, Emgu CV, Tesseract, InnoSetup, GitLab CI/CD** — кейсы 1 и 2. **Confluence, Jira, Bitrix24, Telegram, Git** — кейс 3. **DuckDB** — кейс 4. **MS SQL, MongoDB** — кейс 5. **LLM, RAG, агентные схемы** — кейсы 3 и 4. **Electron, SQLite / FTS4, TipTap, Monaco, Vite, Playwright, CFBF и Blowfish** — кейс 6. **TypeScript, React, three.js, Tailwind CSS, Vite, Vitest, Playwright, Electron, Capacitor, Web Worker, PWA** — страница [3D Chess](products/3dchess.md): свой движок, три оболочки из одной кодовой базы, пять кадров на ней. **React, TypeScript, Vite, Tailwind CSS, canvas, Vitest, Playwright, jsdom** — страница [Теневые Зайцы](products/shadow-rabbit.md): своя игра на собственном рендере, сборка в один файл, восемь кадров на ней.

**C++** — до этих разборов: среда для тренажёров на MFC и DirectX, 1997 год, и то же MFC-приложение, перенесённое в кейсе 6. **ASP.NET, Java, Telerik, DBeaver, LinqPad, Postman, Visual Studio, VS Code, Cursor, Claude Code, Qoder, LM Studio** — в разборах не участвуют: это языки и среды, а не решения, которые здесь разбираются. **TypeScript** участвует только как отменённое решение: план стека кейса 6 под React и TypeScript не построился.

Поправка 16.12.2026: абзац выше написан 15.12.2026, когда в дереве были только шесть кейсов и продукт Human Emulator. С добавлением страницы [3D Chess](products/3dchess.md) **TypeScript** перестаёт быть отменённым решением и становится основным языком одной из страниц (364 файла, 57 430 строк вместе со спеками), а **Cursor, Claude Code и Qoder** из перечня «не участвуют» переезжают в раздел «Как вёлась работа» на той же странице: через них в проект пришло 41 из 630 коммитов. Формулировка 15.12 сохранена как была, ниже — что изменилось.

Второе пополнение 16.12.2026: страница [Теневые Зайцы](products/shadow-rabbit.md) добавляет **React 19.2.6, TypeScript 5.9.3, Vite 7.3.2, Tailwind CSS 4.1.17, Vitest и Playwright** уже как стек своей игры (185 файлов `.ts` и `.tsx`, 59 101 строка), а не как отменённое решение кейса 6 и не как оболочка шахмат: здесь тот же набор собран в один файл, без Electron и без Capacitor.

---

Раздел перенесён на отдельную страницу 15.12.2026 из `README.md`; формулировки не менялись. 16.12.2026 добавлено: страница 3D Chess в перечне применений и поправка к абзацу про TypeScript — обе над этой строкой, перенесённые формулировки не переписаны. Тем же порядком 16.12.2026 добавлена страница «Теневые Зайцы»: строка в перечне применений и вторая поправка — тоже над этой строкой.

Третья поправка 17.12.2026: из перечня систем, с которыми делал интеграции, и из привязки кейса 4 снято название одной учётной программы — по слову владельца от 16.12.2026: в перечне стека её быть не должно, в тексте кейса она остаётся. Дословные строки «было» записаны в базе (06_Резюме_и_витрина), там же назван файл кейса, где эта система читается: `cases/04-ai-chat-data.md`.
