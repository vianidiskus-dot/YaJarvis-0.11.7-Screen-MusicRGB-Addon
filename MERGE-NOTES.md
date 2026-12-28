# YaJarvis 0.11.8-merged · Lite2 API presets + Music RGB editor

База: пакет Lite2 API/screen (0.11.7-fixed) + редактор светомузыки RGB из 0.11.8 MusicEditor.

## Что внутри

1. Фикс вкладки «Системные анимации» (view=clips).
2. Главная заставка API — посегментно + анимация.
3. Встроенные пресеты реакций API (из вашего lite2-screen.json): нельзя «удалить», правка — копия, кнопка «Сбросить к встроенному пресету».
4. Music RGB editor (musicEditor.js) из 0.11.8 в Lighting.
5. Небольшая попытка уменьшить задержку API: ожидание отката громкости 150→40 мс (double_tap всё равно даёт естественную задержку распознавания жеста).

## Сборка (WSL)

```bash
cd YaJarvis-0.11.8-Lite2-merged
rustup target add aarch64-unknown-linux-musl
npm ci && npm run build:panel
./scripts/rs-build.sh 0.11.8-lite2-merged
cp build/jarvis-arm64 /mnt/c/Users/$USER/Desktop/jarvis-arm64
```
