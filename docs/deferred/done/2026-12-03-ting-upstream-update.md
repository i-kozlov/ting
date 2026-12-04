# Вышла новая версия Ting — обновить «по делу»: пересобрать наш Ting поверх неё с исправлениями

Вернуться, когда: в bobuk-io/ting вышел релиз новее 0.7.28 (автор 03.12, Q-5602: «как выйдет обновление, так обновим по делу»; brew сам не обновляет; ничего из brew не удалять).

Сейчас в /Applications/Ting.app — наша сборка (TIN-2): 0.7.28 + PR #52 (меню на всех рабочих столах) + windows-resize-thirds-width (TIN-1, PR #54), подпись Apple Development 47DAZFVB9T, Sparkle выключен. Upstream 0.7.28 — ~/Applications/Ting-0.7.28-upstream.app.
При обновлении: проверить, влиты ли PR #52 и #54 в новый релиз; что не влито — пересобрать поверх релиза тем же id и подписью (разрешение Accessibility сохранится). `brew upgrade ting` без этого затрёт исправления.

Проверка: cmd test "$(gh release view -R bobuk-io/ting --json tagName -q .tagName | tr -d v)" != "0.7.28"
