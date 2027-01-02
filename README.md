# BOBILOCK — Сборка для Deadlock

Скачивайте актуальную версию в разделе **[Releases](https://github.com/noshackleshot/bobilock/releases/latest)** — внутри одного архива **BobilockPack-vX.Y.Z.zip** сразу лежат и автоустановщик (Install.bat / Uninstall.bat), и готовый pak01_dir.vpk.

> **Автообновление:** начиная с 1.4.0, скрипт Install.bat при каждом запуске сам проверяет новый релиз на GitHub, скачивает и проверяет архив по SHA-256, обновляет папку и устанавливает свежую версию автоматически.

---

### 1. Если у тебя **НЕТ модов** (чистый Deadlock)
1. Скачай **BobilockPack-vX.Y.Z.zip** и **распакуй весь архив** в любую папку *(не запускай .bat прямо внутри открытого ZIP)*.
2. Запусти **Install.bat** и нажми **Enter**.
3. Дождись ГОТОВО! и запускай игру.

---

### 2. Если у тебя **УЖЕ ЕСТЬ моды**
Шаги те же — распакуй **BobilockPack-vX.Y.Z.zip** и запусти **Install.bat → Enter**.
- Старые моды не удалятся и останутся на своих местах, а сборка BOBILOCK аккуратно встанет следом.

---

### 3. Если **боишься запускать скрипт** (ручная установка)
1. Скачай **BobilockPack-vX.Y.Z.zip** и достань из него pak01_dir.vpk.
2. Положи pak01_dir.vpk в папку Deadlock\game\citadel\addons\ *(если там уже есть другие pakXX_dir.vpk, переименуй файл в следующий свободный номер по порядку, например pak03_dir.vpk)*.
3. Открой Deadlock\game\citadel\gameinfo.gi в Блокноте, найди блок SearchPaths и добавь **три строки** выше Game_UILanguage citadel_*LANGUAGE*:
`	ext
			Game				citadel/addons
			Mod					citadel
			Write				citadel
`
4. Сохрани файл в кодировке **UTF-8 (без BOM)** и запускай игру.
