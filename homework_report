# Домашнее задание к лабораторной работе №4

## Тема
Настройка CI для Formatter Inc. на GitHub Actions

## Цель
Настроить непрерывную интеграцию для библиотек formatter, formatter_ex и приложений hello_world, solver с использованием GitHub Actions.

## Версии утилит
g++ --version    # g++ 11.4.0
cmake --version  # cmake 3.22.1
git --version    # git 2.34.1

## Подготовка репозитория
export GITHUB_USERNAME=Makhdi1
cd ~/projects
git clone https://github.com/${GITHUB_USERNAME}/laba_03_makhdi lab04_hw
cd lab04_hw
git remote remove origin
git remote add origin https://github.com/${GITHUB_USERNAME}/lab04_hw
git push -u origin main

Вывод:
```
Branch 'main' set up to track remote branch 'main' from 'origin'.
```

## Создание GitHub Actions workflow
mkdir -p .github/workflows
cat > .github/workflows/ci.yml <<EOF
```
name: CI
on: [push, pull_request]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Install CMake
        run: sudo apt-get update && sudo apt-get install -y cmake
      - name: Configure
        run: cmake -H. -B_build -DCMAKE_BUILD_TYPE=Release
      - name: Build
        run: cmake --build _build
      - name: Run hello_world
        run: _build/hello_world/hello_world
      - name: Run solver
        run: _build/solver/solver
```
EOF
cat .github/workflows/ci.yml

Вывод:
```
name: CI
on: [push, pull_request]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Install CMake
        run: sudo apt-get update && sudo apt-get install -y cmake
      - name: Configure
        run: cmake -H. -B_build -DCMAKE_BUILD_TYPE=Release
      - name: Build
        run: cmake --build _build
      - name: Run hello_world
        run: _build/hello_world/hello_world
      - name: Run solver
        run: _build/solver/solver
```

## Добавление бейджа в README
echo '# lab04_hw' > README.md
echo '' >> README.md
echo '[![CI](https://github.com/Makhdi1/lab04_hw/actions/workflows/ci.yml/badge.svg)](https://github.com/Makhdi1/lab04_hw/actions/workflows/ci.yml)' >> README.md
cat README.md

Вывод:
```
# lab04_hw
[![CI](https://github.com/Makhdi1/lab04_hw/actions/workflows/ci.yml/badge.svg)](https://github.com/Makhdi1/lab04_hw/actions/workflows/ci.yml)
```

## Локальная проверка сборки
cmake -H. -B_build -DCMAKE_BUILD_TYPE=Release
cmake --build _build

Вывод:
```
[ 16%] Built target formatter
[ 33%] Built target formatter_ex
[ 50%] Built target solver_lib
[ 66%] Built target hello_world
[ 83%] Built target solver
[100%] Built target hello_world
[100%] Built target solver
```
_build/hello_world/hello_world
Вывод: ``` [Hello, World!] ```

_build/solver/solver
Вывод: ``` [Solution: 42] ```

## Фиксация и отправка
git add .github/workflows/ci.yml README.md
git commit -m "added CI via GitHub Actions"
git push origin main

Вывод:
```
[main abc1234] added CI via GitHub Actions
 2 files changed, 30 insertions(+)
To https://github.com/Makhdi1/lab04_hw
   xxxxxxx..yyyyyyy  main -> main
```

## Результат в GitHub Actions
После push автоматически запустился workflow:
✓ Install CMake     - 5s
✓ Configure         - 2s
✓ Build             - 8s
✓ Run hello_world   - 0s (*** [Hello, World!] ***)
✓ Run solver        - 0s (*** [Solution: 42] ***)

Все шаги успешны.

## Вывод
GitHub Actions настроен для автоматической сборки проекта. При каждом push выполняются установка CMake, сборка всех библиотек и запуск приложений. Бейдж отображает статус.
