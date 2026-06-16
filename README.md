# Gothic 1 & Gothic 2 для macOS (OpenGothic)

Открытая реимплементация Gothic 1 и Gothic 2: Ночь Ворона для macOS.

На основе [OpenGothic](https://github.com/Try/OpenGothic) от Try.

## Требования

- macOS 13+ (Intel или Apple Silicon)
- Gothic 1 и/или Gothic 2: Ночь Ворона

## Установка

1. Скачайте `.app` для вашей игры
2. Перетащите в папку «Программы» или любое удобное место
3. Игры ищут данные в `~/Desktop/Gothic` или `~/Desktop/Gothic II`

## Ручной путь к игре

```bash
"Gothic II - OpenGothic.app/Contents/MacOS/gothic2" -g "/путь/к/gothic2"
```

## Возможности

- Рендеринг Vulkan/Metal с современной графикой
- Поддержка трассировки лучей (опционально)
- Меш-шейдеры (опционально)
- SSAO, объёмный туман, отражения в экранном пространстве
- Нативный macOS.app

## Сборка из исходников

```bash
brew install glslang cmake
git clone --recurse-submodules https://github.com/Try/OpenGothic.git
cd OpenGothic
cmake -H. -Bbuild -DCMAKE_BUILD_TYPE:STRING=RelWithDebInfo
cmake --build ./build --target Gothic2Notr
```

## Лицензия

OpenGothic распространяется под лицензией MIT. Gothic — торговая марка Piranha Bytes.
