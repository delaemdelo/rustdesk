# HANDOFF — rustdesk (форк delaemdelo)

> Рабочий журнал по этому проекту. Апстрим: `rustdesk/rustdesk` (remote `origin`).
> Ветка `main` = `e52d5a3c7` (клиент v1.5.5). Клон удалялся после остановки
> сборки — при продолжении переклонировать и идти по этой инструкции.

## Что это
Клиент удалённого рабочего стола RustDesk (Flutter UI + Rust-ядро).
Серверная часть (hbbs/hbbr) — в отдельном репо rustdesk-server (собрана, см. его HANDOFF).

## Требования к сборке Linux
### Системные пакеты (по README)
```bash
apt install -y zip g++ gcc git curl wget nasm yasm libgtk-3-dev clang \
  libxcb-randr0-dev libxdo-dev libxfixes-dev libxcb-shape0-dev \
  libxcb-xfixes0-dev libasound2-dev libpulse-dev cmake make libclang-dev \
  ninja-build libgstreamer1.0-dev libgstreamer-plugins-base1.0-dev
```
### Rust
- stable через rustup (проверено: rustc 1.100.1)
- Субмодуль: `git submodule update --init --depth 1` (libs/hbb_common)

## ГЛАВНАЯ ГРАБЛЯ: crates из vcpkg
Крейт `scrap` (захват экрана, libs/scrap/build.rs:82) требует **VCPKG_ROOT** —
Microsoft vcpkg с пакетами `libyuv`, `libvpx` (для полного билда: opus, aom).
Без него сборка падает:
```
thread 'main' panicked at libs/scrap/build.rs:82:
Couldn't find VCPKG_ROOT, also can't fallback to homebrew...
```
Решение:
```bash
git clone https://github.com/microsoft/vcpkg ~/vcpkg
~/vcpkg/bootstrap-vcpkg.sh
export VCPKG_ROOT=~/vcpkg
~/vcpkg/vcpkg install libyuv libvpx   # + opus aom по необходимости
```

## Статус сборки в GitBox
- Дошли до крейта `scrap` (~20 мин компиляции, 2.6 ГБ в target/)
- Падение на VCPKG_ROOT (см. выше) — окружение vcpkg не разворачивали
- Контейнер при полной сборке испытывает нехватку ОЗУ: рекомендуются
  `CARGO_BUILD_JOBS=2` и/или swap, иначе возможен рестарт контейнера

## План продолжения
```bash
git clone https://github.com/delaemdelo/rustdesk.git && cd rustdesk
git submodule update --init --depth 1
# развернуть vcpkg (см. выше), затем:
source $HOME/.cargo/env
CARGO_BUILD_JOBS=2 cargo build --release
# результат: target/release/rustdesk (+ librustdesk.so для Flutter-обёртки)
```

## Особенности
- Фронтенд — Flutter (flutter/), для полного GUI-билда нужен Flutter SDK;
  cargo build даёт только Rust-часть.
- Официальный CI: .github/workflows/flutter-build.yml — там готовые
  docker-образы для сборки.
- Артефакты (target/, ~2.6 ГБ) в git не входят.
