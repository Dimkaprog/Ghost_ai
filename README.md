# Ghost

Локальный ИИ-помощник для VS Code: чат, автодополнение и правки кода. Модель работает на вашем компьютере, без интернета.

## Требования

- Windows 10/11 x64
- VS Code 1.146 или новее
- 8 ГБ ОЗУ (лучше 16)
- Желательно видеокарта с Vulkan, подойдёт и встроенная. Без неё работает на процессоре, но медленнее.

## Установка

**1. Расширение.** Скачайте [`ghost-0.2.3.vsix`](ghost-0.2.3.vsix) (кнопка «Download raw file» на странице файла). В VS Code: `Ctrl+Shift+X` → `...` вверху панели → **Install from VSIX...** → выберите файл.

Или из терминала:

```
code --install-extension ghost-0.2.3.vsix
```

**2. Модель.** Нужен файл `.gguf`. Рекомендую **Qwen2.5-Coder-3B-Instruct, Q5_K_M** (~2,4 ГБ):

- напрямую: [huggingface.co/Qwen/Qwen2.5-Coder-3B-Instruct-GGUF](https://huggingface.co/Qwen/Qwen2.5-Coder-3B-Instruct-GGUF) → файл `qwen2.5-coder-3b-instruct-q5_k_m.gguf`;
- или через [LM Studio](https://lmstudio.ai) - Ghost сам находит модели в `~/.lmstudio/models`.

**3. Запуск.** Перезапустите VS Code. Справа откроется панель Ghost, внизу появится уведомление «выберите модель .gguf» → **Выбрать модель** → укажите файл. Через 5-15 секунд модель загрузится, и в строке состояния появится `Ghost`.

Чат открывается `Ctrl+Alt+G`. Если что-то не работает - `Ctrl+Shift+P` → `Ghost: Показать лог`.
