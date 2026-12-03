# clan_plugin_un_minecraft_paper




## 🇬🇧 English

**[ClanPlugin]** is a modern, high-performance clan system for Minecraft servers. Let your players unite, build bases, level up their clans, and dominate the server!

### ✨ Features
* **Complete Clan Management:** Create, disband, invite, kick, and promote members with an intuitive rank system (Leader, Officer, Member).
* **Clan Chat & PvP Toggle:** Private clan chat channel and friendly-fire protection.
* **Clan Home & Storage:** Shared clan base teleportation (`/clan home`) and virtual clan ender-chest/bank.
* **Leveling & Economy:** Vault integration for clan creation costs and clan bank deposits.
* **Database Support:** Fast asynchronous saving via SQLite (default) or MySQL/MariaDB.
* **HEX & PlaceholderAPI:** Full gradient support and placeholders for chat, tab, and scoreboards.

### 📦 Installation
1. Download `[ClanPlugin].jar` from the [Releases](link_to_releases) page.
2. Put it into your server's `/plugins/` folder *(Optional: install Vault & PlaceholderAPI)*.
3. Restart your server.
4. Edit `/plugins/[ClanPlugin]/config.yml` and run `/clan reload`.

### ⌨️ Commands & Permissions

| Command | Description | Permission |
| :--- | :--- | :--- |
| `/clan create <tag> <name>` | Create a new clan | `clan.create` |
| `/clan invite <player>` | Invite a player to your clan | `clan.invite` |
| `/clan join <name>` | Accept a clan invitation | `clan.join` |
| `/clan leave` | Leave your current clan | `clan.leave` |
| `/clan kick <player>` | Kick a member from the clan | `clan.kick` |
| `/clan chat <message>` | Send a message to clan chat | `clan.chat` |
| `/clan sethome` / `/clan home` | Set or teleport to the clan home | `clan.home` |
| `/clan pvp` | Toggle friendly fire | `clan.pvp` |
| `/clan reload` | Reload configuration *(Admin)* | `clan.admin` |

### 🧩 Placeholders (PlaceholderAPI)
* `%[clanplugin]_tag%` — Displays the player's clan tag.
* `%[clanplugin]_name%` — Displays the full clan name.
* `%[clanplugin]_role%` — Displays the player's rank in the clan.
* `%[clanplugin]_members_online%` — Online members count.

### ⚙️ Configuration Example
<details>
<summary>Click to view <code>config.yml</code></summary>

```yaml
database:
  type: SQLITE # SQLITE or MYSQL

clan:
  creation-cost: 5000.0
  max-members: 15
  min-tag-length: 3
  max-tag-length: 5
  default-pvp: false

messages:
  prefix: "<gradient:#ff4b1f:#ff9068>[Clans]</gradient> &7» "
```
</details>

---

## 🇷🇺 Русский

**[ClanPlugin]** — это современная и производительная система кланов для серверов Minecraft. Позвольте игрокам объединяться, развивать свой клан, общаться в закрытом чате и захватывать топ сервера!

### ✨ Особенности
* **Гибкое управление:** Создание, роспуск, приглашения, кики и система рангов (Лидер, Офицер, Участник).
* **Клановый чат и PvP:** Приватный чат для соклановцев и защита от урона по своим (Friendly Fire).
* **Клановый дом и казна:** Общая точка телепортации (`/clan home`) и общий банк/хранилище клана.
* **Экономика и прокачка:** Поддержка Vault для платного создания клана и пополнения казны.
* **Базы данных:** Асинхронное сохранение через SQLite (по умолчанию) или MySQL/MariaDB без лагов.
* **HEX и PlaceholderAPI:** Поддержка градиентов и плейсхолдеров для вывода тега в чат, таб и скорборд.

### 📦 Установка
1. Скачайте `[ClanPlugin].jar` во вкладке [Релизы](ссылка_на_релизы).
2. Поместите файл в папку `/plugins/` *(Рекомендуется установить Vault и PlaceholderAPI)*.
3. Перезагрузите сервер.
4. Настройте плагин в `/plugins/[ClanPlugin]/config.yml` и выполните `/clan reload`.

### ⌨️ Команды и права (Permissions)

| Команда | Описание | Право (Permission) |
| :--- | :--- | :--- |
| `/clan create <тег> <название>` | Создать новый клан | `clan.create` |
| `/clan invite <игрок>` | Пригласить игрока в клан | `clan.invite` |
| `/clan join <название>` | Принять приглашение в клан | `clan.join` |
| `/clan leave` | Покинуть текущий клан | `clan.leave` |
| `/clan kick <игрок>` | Исключить участника из клана | `clan.kick` |
| `/clan chat <сообщение>` | Написать в клановый чат | `clan.chat` |
| `/clan sethome` / `/clan home` | Установить или телепортироваться на базу | `clan.home` |
| `/clan pvp` | Включить/выключить урон по соклановцам | `clan.pvp` |
| `/clan reload` | Перезагрузить конфиг *(Админ)* | `clan.admin` |
