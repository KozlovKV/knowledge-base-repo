# HTML

# Содержание
- [HTML](#html)
- [Содержание](#содержание)
- [Список тэгов](#список-тэгов)
- [Доступность](#доступность)
- [`<button>`](#button)
- [`<dialog>`](#dialog)
- [Popover API](#popover-api)
- [Events](#events)
  - [Направление ивентов](#направление-ивентов)
  - [`CustomEvent`](#customevent)
  - [`addEventListener`](#addeventlistener)
- [Secure context](#secure-context)
- [Payment request API](#payment-request-api)
- [WebRTC (real-time communication) API](#webrtc-real-time-communication-api)


# Список тэгов

# Доступность

# `<button>`
[Полная спека](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/button)

Некоторые атрибуты:
- `type`
  - `submit` - отправить форму (если она есть)
  - `reset` - сбросить все контролируемые значения
  - `button` - не делает особых действий (что-то надо делать через обработчик самого клика)
- `name`, `value` - играют ту же роль, что и у инпутов
- `commandFor="controlledElementId"` - делает кнопку контролирующим элементом для элемента с указанным ID
- `command` - какую команду исполнить для контролируемого элемента
  - `"show-modal"` - показать `<dialog>` как модалку
  - `"close"` - закрыть `<dialog>`
  - `"request-close"` - вызвать событие `cancel` `<dialog>` - его можно отметить, иначе диалог будет закрыт
  - `"show-popover"`/`"hide-popover"`/`"toggle-popover"` - подробнее про Popover
- `form="formID"` - указать ID контролируемой формы (по умолчанию ближайшая форма-предок)
- `formaction="url"` - переписать URL контролируемой формы
- `formaction="post/get/dialog"` - переписать метод контролируемой формы

# `<dialog>`
*[Дописать](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/dialog)*

# Popover API
*[Дописать](https://developer.mozilla.org/en-US/docs/Web/API/Popover_API)*

# Events
[Спека объекта `Event`](https://developer.mozilla.org/en-US/docs/Web/API/Event)

Ивентов очень много - полный список с разеделением по разделам можно найти в [этой таблице](https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model/Events#event_index) - в целом, если у нас возникает вопрос вроде "а как узнать о том, что-то внешнее произошло? (или что-то, над чем нет прямого контроля)", ответ почти наверняка - через ивенты

## Направление ивентов
Ивенты проходят через 2 фазы: захват и всплытие:
- захват (capturing) - ивент проходит от корня до цели ивента
- всплытие (bubbling) - ивент всплывает от цели до верха - по умолчанию обработчики ловят ивент на этой фазе
 
Можно остановить дальнейшее движение ивента при помощи двух методов `Event`:
- `stopPropagation()` - не идти дальше этого элемента (у него отработают все обработчики)
- `stopImmediatePropagation()` - остановить движение на текущем обработчике
- В первую очередь это будет влиять на фазу всплытия, однако, если мы поместили обработчик на фазу захвата, то он может отменить и дальнейший проход ивента вглубь
- Не отменяет дэфолтное поведение - для этого нужен `Event.preventDefault()`

## `CustomEvent`
Свои ивенты с доп. полями можно задать через `CustomEvent`, третьим аргументом можно задать особые свойства ивента

## `addEventListener`
Несколько обработчиков одного ивента на одном и том же элементе будут исполнены в порядке добавления

По большей части инфа уже известна, напишу по третий аргумент:
- `bool` - поставить слушатель на фазу захвата
- object
  - `signal: AbortController.signal` - позволяет прервать обработку ивента через внешний `AbortController` и удалить обработчик
  - `capture: bool` - поставить слушатель на фазу захвата - по умолчанию `false`
  - `once: bool` - отработать один раз (затем удалится) - по умолчанию `false`
  - `passive: bool` - гарантирует, что обработчик не вызовет `Event.preventDefault()` (даже если его вызвать, он не сработает) - по умолчанию `false`

# Secure context
*[Дописать](https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Secure_Contexts)*

# Payment request API
*[Дописать](https://developer.mozilla.org/en-US/docs/Web/API/Payment_Request_API)*

# WebRTC (real-time communication) API
*[Дописать](https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API)*

