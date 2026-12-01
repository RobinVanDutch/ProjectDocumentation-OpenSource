# Proposal: личные группы встреч, удаление по роли, карточка из календаря

> Сессия 2026-11-30. Ветка `FUSIO-1307-livekit-shared-link` репозитория `intabia-fusion/platform`,
> всё в рабочем дереве, без коммитов. Стенд: dev-server `:8080`, воркспейс
> `ws-6af5386f-768a4ea9e6-a11036`, `dev-transactor-1` пересобран под модель с `MeetingGroup.meetings`.

## Why

Владелец разобрал раздел встреч на стенде и нашёл четыре расхождения с задуманным поведением и один
дефект календаря:

1. **Удаление карточки встречи означало не то, что нужно.** Гость, удаляя карточку у себя, должен
   выходить из встречи, а автор — удалять встречу целиком; на практике удаление автором открывало
   вопрос «это событие / это и следующие / все» (штатное действие календаря для повторяющегося
   события), а встреча оставалась в списке.
2. **Списки показывали чужие встречи.** Вкладки «Встречи» и «Группы» перечисляли все встречи
   воркспейса, а не те, где человек участник.
3. **Группы были общими.** Группа, созданная одним человеком, показывалась всем: приглашённый видел
   встречу под чужой группой, а не «без группы», и не мог разложить её по своим.
4. **Событие встречи в календаре открывало быстрый редактор** вместо окна встречи — и кликом по
   плитке, и кликом по всплывающей подсказке.
5. **Модалка «Гостевая ссылка готова» прилипала к области контента** и растягивалась на всю ширину.

## What changes

| #   | Требование владельца                                                            | Суть изменения                                                                                     |
| --- | ------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| 1   | «Гость удаляет — значит выходит; автор удаляет — значит удаляет»                | Серверный триггер: удаление карточки участником = `$pull members`, автором — снос встречи и серии  |
| 2   | «Никакого выбора области при удалении»                                          | Действие `DeleteMeetingSeries` перекрывает `view.action.Delete` и `calendar.action.DeleteRecEvent` |
| 3   | «Показывать только мои встречи»                                                 | `baseQuery: { members: { $in: [me] } }` в таблице встреч и во вкладке групп                        |
| 4   | «Группы у каждого свои; я пригласил человека — у него встреча без группы»       | Личная группировка: `MeetingGroup.meetings` для чужих встреч + секции только по моим группам       |
| 5   | «Верни нормальный вид групп» (после регрессии UI)                               | Вкладка собрана из штатных `ListHeader` / `ListItem` / `MeetingListCaption` / `ExpandCollapse`     |
| 6   | «Событие в календаре открывает настройки/инфо о встрече, а не быстрый редактор» | Клик по плитке и по тултипу идёт через `openEventCard`; резолвер находит встречу и без миксина     |
| 7   | «Модалка ссылки по центру и аккуратная вёрстка»                                 | `showPopup(..., 'center')`, `width="medium"`, поле ссылки + кнопка-иконка копирования              |

## Impact

- `server-plugins/love-resources/src/index.ts` — `removeMeetingOfSeries`, `leaveMeetingOfRemovedCopy`,
  `personOfSocialId`, ветка удаления в `OnEventUpdate`; тесты `onEventUpdate.test.ts` (28 тестов).
- `models/love/src/index.ts` — поле `MeetingGroup.meetings`, действие `DeleteMeetingSeries`.
  `models/love/src/plugin.ts` — идентификатор действия.
- `plugins/love/src/types.ts` — `MeetingGroup.meetings`.
- `plugins/love-resources/src/groups.ts` — `isMine`, `myGroupOf`, `meetingGroupSections`,
  `assignMeetingToGroup`, `createMeetingGroup(name, meetings, groups)`.
- `plugins/love-resources/src/components/MeetingGroupsView.svelte` — вкладка «Группы» на штатных
  компонентах списка (личные секции).
- `plugins/love-resources/src/components/MeetingsView.svelte` — фильтр по участию в таблице.
- `plugins/love-resources/src/components/MeetingGroupPopup.svelte`, `PermanentMeetingsHeaderActions.svelte`,
  `EditMeeting.svelte`, `MeetingMemberWindow.svelte`, `PermanentMeetingForm.svelte` — только мои
  встречи и мои группы; гостю не показывается редактирование встречи.
- `plugins/love-resources/src/index.ts` — `resolveMeetingCard` (поиск встречи по `event`),
  `mayConfigure`, `mayConfigureMeeting`.
- `plugins/calendar-resources/src/components/EventPresenter.svelte` — клик по тултипу через `openEventCard`.
- `plugins/view-resources/src/index.ts` — аддитивные экспорты `ListHeader`, `ListItem`.
- `plugins/love-resources/src/components/MeetingLinkReadyPopup.svelte` — центр экрана и вёрстка.

## Non-goals

- Не меняем модель сессии, гостевой вход, RSVP, ссылки и пароль.
- Не добавляем миграцию существующих групп: старые данные работают через `PermanentMeeting.group`,
  поле `meetings` пишется только для встреч чужого автора (решение зафиксировано в `design.md`).
- Не трогаем `view-resources` по существу: только два экспорта уже существующих компонентов.
