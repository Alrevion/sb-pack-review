# sb-pack-review

Содержит правила и Markdown-очередь для повторной проверки `volatile`-атомов, старых `seed` и просроченных обязательств.

Пак ничего не удаляет и не переписывает автоматически. Решение об архивировании или повышении класса атома принимает пользователь после проверки.

## Что установится

- `plugins/retentions/sb-pack-review/` — манифест и правила retention;
- `surfaces/sb-pack-review/queue.md` — шаблон очереди повторной проверки.

## Установка

Из официального реестра SBP:

```bash
sb install alrevion/sb-pack-review /path/to/vault
sb check /path/to/vault
sb doctor /path/to/vault
```

Можно установить локальный каталог вместо реестра:

```bash
sb install /path/to/sb-pack-review /path/to/vault
```

Release-архив также поддерживается через `sb install <url-to-tar.gz> /path/to/vault --sha256 <hash>`.

## Как пользоваться

1. Откройте `queue.md` или попросите агента составить очередь по правилам пака.
2. Проверьте атомы с просроченным `recheck`, старые `seed` и просроченные `commitment`.
3. Архивируйте или меняйте атомы только после ручного подтверждения.

Подробные правила и поля шаблонов: `plugins/**/USAGE.md`.

## Важно

- Повторно проверяйте `volatile`-атомы, когда наступил `recheck`.
- Показывайте `seed` возрастом не менее 90 дней, которые ещё не промотированы.
- Держите `commitment.due` видимым в очереди.
- Не превращайте `seed` в `verified`-протокол автоматически.

## Лицензия

PolyForm Noncommercial License 1.0.0. Required Notice: Copyright (c) 2026 Alrevion
(https://alrevion.com). Коммерческая лицензия: `COMMERCIAL-LICENSE.md`
(`team@alrevion.com`).
