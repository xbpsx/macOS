Сам `git` установился с помощью [[xcode]], но если нужно установить отдельно

```bash
brew install git
```

[[#Базовая настройка Git]]
[[#Создание SSH-ключа для GitHub]]
[[#Добавление SSH-ключа в GitHub]]

---
### Базовая настройка Git

Укажите имя и email (используются для коммитов):

```bash
git config --global user.name "Ваше Имя"
git config --global user.email "ваш_email@example.com"
```

Дополнительные настройки:

```bash
git config --global init.defaultBranch main # Установка ветки по умолчанию
git config --global core.editor "nano" # Редактор по умолчанию (можно заменить на code, vim и т.д.)
```

Проверьте настройки:

```bash
git config --list
```

---
### Создание SSH-ключа для GitHub

Сгенерируйте SSH-ключ (замените `your_email@example.com`):

```bash
ssh-keygen -t ed25519 -C "your_email@example.com"
```

- Нажмите Enter для сохранения в стандартную папку `~/.ssh/`.

- По желанию установите парольную фразу.

Запустите SSH-агент и добавьте ключ:

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

---
### Добавление SSH-ключа в GitHub

Скопируйте ключ в буфер обмена:

```bash
pbcopy < ~/.ssh/id_ed25519.pub
```

Добавьте ключ в GitHub:

1. Перейдите в **Settings** → **SSH and GPG keys** → **New SSH key**.

2. Вставьте ключ из буфера и сохраните.

Проверьте подключение:

```bash
ssh -T git@github.com
```

Вы должны увидеть: `Hi username! You've successfully authenticated...`