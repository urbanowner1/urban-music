<div align="center">

# ⚡ URBAN·MUSIC

**Современный кроссплатформенный аудиоплеер с динамической генеративной аурой и синхронизацией текстов.**

[![Release](https://img.shields.io/github/v/release/urbanowner1/urban-music?style=for-the-badge&color=00e5ff)](https://github.com/urbanowner1/urban-music/releases/tag/v1.0.0)
[![Platform](https://img.shields.io/badge/Platform-Web%20%7C%20Windows%20%7C%20Android-2463eb?style=for-the-badge&logo=electron)](https://github.com/urbanowner1/urban-music)
[![License](https://img.shields.io/badge/License-MIT-white?style=for-the-badge)](LICENSE)

<br/>

[✨ Запустить веб-плеер](https://urbanowner1.github.io/urban-music/#/urbanmusic/web) • [💾 Скачать Windows (.exe)](https://github.com/urbanowner1/urban-music/releases/download/v1.0.0/URBAN_MUSIC_Setup.exe) • [📱 Скачать Android (.apk)](https://github.com/urbanowner1/urban-music/releases/download/v1.0.0/app-debug.apk)

</div>

---

## 🎧 О проекте

**URBAN·MUSIC** — легковесный, отзывчивый плеер без тяжелых сторонних фреймворков. Построен на чистом HTML5, Web Audio API и Canvas 2D. 

Доступен онлайн через GitHub Pages и в виде нативных установщиков для Windows и Android.

---

## 📥 Загрузка и установка

### 💻 Windows
Готовый инсталлятор с автоматической интеграцией в проводник, ассоциацией аудиоформатов и иконкой:
* **[Скачать URBAN_MUSIC_Setup.exe (v1.0.0)](https://github.com/urbanowner1/urban-music/releases/download/v1.0.0/URBAN_MUSIC_Setup.exe)**

### 📱 Android
Установочный пакет с аппаратным ускорением WebView:
* **[Скачать app-debug.apk (v1.0.0)](https://github.com/urbanowner1/urban-music/releases/download/v1.0.0/app-debug.apk)**

### 🌐 Онлайн-версия
* **[Открыть плеер в браузере](https://urbanowner1.github.io/urban-music/#/urbanmusic/web)** — работает без установки.

---

## ✨ Ключевые возможности

* **🌊 Спектральная Аура:** 6-полосный динамический шейдер с анализом частот и частотой обновления 60 FPS.
* **🎨 Авто-палитра:** Распознавание доминирующего цвета обложки через ID3-парсер с плавной сменой темы интерфейса.
* **🎤 Тексты и караоке:** Автоматический поиск таймингов через AI Sync или ручная загрузка файлов формата `.lrc`.
* **🎛️ Audio FX:** Двухполосный эквалайзер (Bass Boost, Treble Clarity) и настраиваемый таймер сна.
* **📁 Локальные файлы:** Воспроизведение треков напрямую с диска через `Blob URL` (поддержка MP3, FLAC, WAV, OGG, M4A).
* **☁️ Облачная база:** Синхронизация треков и медиатеки через Supabase.

---

## 🕹️ Режимы визуализации

| Режим | Описание | Оптимальное применение |
| :--- | :--- | :--- |
| **Default** | Полноценная жидкостная плазма, реагирующая на биты и высокие частоты | Повседневное использование |
| **Режим 1** | Приглушенная, плавная и менее контрастная аура | Ночное прослушивание в темноте |
| **Режим 2** | Полное отключение эффектов, глубокий черный OLED-фон | Минимализм и экономия заряда батареи |

---

## ⌨️ Горячие клавиши

* `Space` — Воспроизведение / Пауза (с мягким Fade-затуханием звука)
* `Esc` — Закрыть открытое модальное окно
* `Клик по строке караоке` — Мгновенная перемотка к выбранному фрагменту

---

## 🛠️ Сборка из исходников

```powershell
# Клонирование репозитория
git clone [https://github.com/urbanowner1/urban-music.git](https://github.com/urbanowner1/urban-music.git)
cd urban-music

# Сборка десктопного дистрибутива Windows
npm install
npx electron-packager . "URBAN MUSIC" --platform=win32 --arch=x64 --out=dist --icon=icon.ico --overwrite
& "C:\Program Files (x86)\Inno Setup 6\ISCC.exe" installer.iss

# Сборка мобильного APK
npx cap sync android
cd android
.\gradlew assembleDebug
