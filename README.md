# inbox

Мысль в Телеграм → `inbox/` → ночью карточка в `cards/` → вердикт → proposal в OpenSpec.

Нужен только Python 3.9+. Ставить ничего не надо.

## На машине, которая всегда включена

1. Создай бота у @BotFather. Скопируй `inbox.py` в `~/inbox.py`, а `env.example` в `~/.config/inbox.env`, впиши токен, путь и модель. Затем `chmod 600 ~/.config/inbox.env`.
2. Узнай свой id: запусти бота с пустым `TG_USER_ID` и напиши ему что угодно.

   ```sh
   set -a; . ~/.config/inbox.env; set +a
   python3 ~/inbox.py bot
   ```

   Впиши id в `inbox.env`. Без него бот ничего не сохраняет, чужих игнорирует.
3. Создай `~/.config/systemd/user/inbox.service`:

   ```ini
   [Unit]
   Description=Telegram inbox

   [Service]
   EnvironmentFile=%h/.config/inbox.env
   ExecStart=/usr/bin/python3 %h/inbox.py bot
   Restart=always
   RestartSec=5

   [Install]
   WantedBy=default.target
   ```

   ```sh
   systemctl --user daemon-reload
   systemctl --user enable --now inbox
   sudo loginctl enable-linger "$USER"
   ```
4. Карточки каждую ночь в 5:00, через `crontab -e`:

   ```
   0 5 * * * set -a; . $HOME/.config/inbox.env; set +a; python3 $HOME/inbox.py cards >> $HOME/inbox.log 2>&1
   ```
5. Добавь папку с заметками в Syncthing.

## На ноуте, раз в неделю

Открой `cards/` в Obsidian и впиши вместо `___` одно из: `proposal`, `оставить`, `выкинуть`, `сделано`.
Потом загрузи свой `inbox.env` (тут хватит `NOTES_DIR` и `AGENT_CMD`), как в шаге 2, и запусти:

```sh
python3 inbox.py sort
python3 inbox.py propose КАРТОЧКА ПУТЬ_К_РЕПЕ
```

## Что значат реакции

- 👍 текст на диске
- ✍ правка на диске (старая реакция на секунду пропадает)
- 🤔 текста не было (голосовое, фото без подписи), **ничего не сохранено**
- реакции нет: бот лежит. Телеграм хранит сообщения до 24 часов и отдаст их, когда бот поднимется

## Что надо знать

- Похожее ищется только на GitHub. «Ничего похожего» не значит, что этого нет.
- Если модель не отвечает, скрипт делает три попытки и переходит на `LLM_FALLBACK`. Не вышло и там, заметка ждёт следующего запуска.
- Нетронутое 30 дней уезжает в `archive/`. Ничего не удаляется.
- Текст заметок уходит в тот LLM, который ты указал, а поисковые запросы из них в GitHub.
