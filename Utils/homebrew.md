[[#Установка]]
[[#Как использовать]]

---
# Установка

Сначала нам нужно установить [[xcode]], чтобы стал доступен `homebrew`

**Установка**

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

- **Внимательно читайте запросы скрипта**.

- При запросе пароля введите пароль текущего пользователя.

**Для процессоров Apple Silicon**

```bash
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zshrc
```

Примените изменения:

```bash
source ~/.zshrc
```

Проверка установки:

```bash
brew doctor
```

- Если видите **"Your system is ready to brew"** — установка прошла успешно.

Первоначальное обновление:

```bash
brew update && brew upgrade
```

---
## Как использовать

**Пакетный менеджер** для macOS (и Linux) - "отсутствующий менеджер пакетов для macOS". Позволяет устанавливать ПО через терминал.

**История кратко**

- Создан **Максом Хоуэллом** в 2009 году

- Написан на **Ruby**

- Стал стандартом де-факто для разработчиков на macOS

- Девиз: _"Install the stuff you need that Apple didn't"_

##### Команды homebrew

```bash
# install
brew install package_name      # Установка пакета
brew install --cask app_name   # GUI-приложения

# updates
brew update                    # Обновить Homebrew
brew upgrade                   # Обновить все пакеты
brew upgrade package_name      # Обновить конкретный пакет

# search and info
brew search text               # Поиск пакетов
brew info package_name         # Информация о пакете
brew list                      # Список установленного

# managment
brew uninstall package_name    # Удаление
brew cleanup                   # Очистка кэша
brew doctor                    # Диагностика проблем
```

##### Управление версиями языков

```bash
brew install pyenv            # Менеджер версий Python
brew install nvm              # Менеджер версий Node.js
brew install rbenv            # Менеджер версий Ruby
```

##### Сервисы (демоны)

```bash
brew services list           # Список сервисов
brew services start mysql    # Запуск сервиса
brew services stop mysql     # Остановка сервиса
```

##### Brewfile - воспроизводимость окружения

```bash
# Сохранить текущие пакеты
brew bundle dump

# Восстановить из Brewfile
brew bundle
```

##### Кастомные репозитории (taps)

```bash
brew tap user/repo        # Добавить сторонний репозиторий
```

###### Анализ зависимостей

```bash
brew deps package_name    # Показать зависимости
brew uses package_name    # Кто использует этот пакет
```


