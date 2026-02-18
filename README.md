# ToDeskAI Releases

Публичный репозиторий с релизами ToDeskAI.

## Скачать

Последние сборки доступны в разделе [Releases](https://github.com/bintocher/todeskai_releases/releases).

### Платформы

| Платформа | Архитектура | Формат |
|-----------|-------------|--------|
| macOS | ARM (Apple Silicon) | `.dmg` |
| macOS | Intel (x86_64) | `.dmg` |
| Linux | x86_64 | `.AppImage`, `.deb` |
| Windows | x86_64 | `.msi`, `.exe` |

## Установка

### macOS

1. Скачайте `.dmg` файл для вашей архитектуры
2. Откройте `.dmg` и перетащите ToDeskAI в Applications
3. При первом запуске: правый клик → Открыть (для обхода Gatekeeper)

### Linux

```bash
# AppImage
chmod +x ToDeskAI-*.AppImage
./ToDeskAI-*.AppImage

# Debian/Ubuntu
sudo dpkg -i todeskai_*.deb
```

### Windows

Запустите установщик `.msi` или `.exe` и следуйте инструкциям.

## Ядро

Исходный код ядра: [todeskai_core](https://github.com/bintocher/todeskai_core) (приватный репозиторий)

---

**ToDeskAI** — лёгкий AI-ассистент с мульти-чатом LLM, LLM Proxy и встроенными модулями.
