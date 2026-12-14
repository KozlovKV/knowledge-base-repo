# JavaScript

# Содержание

- [JavaScript](#javascript)
- [Содержание](#содержание)
- [Событийный цикл и среда выполнения](#событийный-цикл-и-среда-выполнения)
  - [Событийный цикл: микро- и макрозадачи](#событийный-цикл-микро--и-макрозадачи)
    - [settimeout-iv](#settimeout-iv)
    - [setTimeout-0ms](#settimeout-0ms)
    - [setTimeout-2](#settimeout-2)
    - [setTimeout-III](#settimeout-iii)
    - [requestanimationframe](#requestanimationframe)
  - [Микрозадачи](#микрозадачи)
  - [JavaScript execution model](#javascript-execution-model)
- [Промисы и асинхронность](#промисы-и-асинхронность)
  - [Async JS: введение, промисы, async/await (MDN)](#async-js-введение-промисы-asyncawait-mdn)
    - [Promise-executor-IV](#promise-executor-iv)
    - [Promise-executor-II](#promise-executor-ii)
  - [Async/await](#asyncawait)
    - [async](#async)
    - [return-await](#return-await)
    - [async-await](#async-await)
  - [Цепочки промисов](#цепочки-промисов)
    - [Promise-Order-III](#promise-order-iii)
    - [promise-order-II](#promise-order-ii)
    - [4-Promise-then-callbacks-II](#4-promise-then-callbacks-ii)
  - [Promise API](#promise-api)
  - [Пройти тест по JS + React ещё раз (в чате)](#пройти-тест-по-js--react-ещё-раз-в-чате)
    - [Promise-prototype-finally](#promise-prototype-finally)
  - [Практика: реализовать Promise.all (BFE.dev #32)](#практика-реализовать-promiseall-bfedev-32)
    - [Promise-all](#promise-all)
    - [Promise-all-II](#promise-all-ii)
  - [Практика: реализовать Promise.any без Promise.race, any и await (BFE.dev #34)](#практика-реализовать-promiseany-без-promiserace-any-и-await-bfedev-34)
  - [Практика: реализовать Promise.allSettled (BFE.dev #33)](#практика-реализовать-promiseallsettled-bfedev-33)
  - [Практика: реализовать Promise.race (BFE.dev #35)](#практика-реализовать-promiserace-bfedev-35)
  - [AbortController](#abortcontroller)
- [Области видимости и функции](#области-видимости-и-функции)
  - [Замыкание](#замыкание)
    - [closure-1](#closure-1)
    - [block-scope-1](#block-scope-1)
  - [var](#var)
    - [try-catch](#try-catch)
    - [function](#function)
  - [Объект функции, NFE](#объект-функции-nfe)
    - [undefined](#undefined)
  - [Практика: Event Emitter (Т-Банк)](#практика-event-emitter-т-банк)
- [Обработка исключений](#обработка-исключений)
  - [try / catch / finally](#try--catch--finally)
    - [try-catch-finally](#try-catch-finally)
    - [try-catch-finally-2](#try-catch-finally-2)
- [Контекст вызова](#контекст-вызова)
  - [Методы объекта, this](#методы-объекта-this)
    - [this-VII](#this-vii)
    - [this-II](#this-ii)
  - [Reference Type](#reference-type)
  - [call/apply и декораторы](#callapply-и-декораторы)
    - [Function-call](#function-call)
  - [Привязка контекста, bind](#привязка-контекста-bind)
- [Прототипы, классы и свойства объектов](#прототипы-классы-и-свойства-объектов)
  - [Прототипное наследование](#прототипное-наследование)
    - [Inheritance](#inheritance)
  - [F.prototype](#fprototype)
    - [constructor](#constructor)
  - [Встроенные прототипы](#встроенные-прототипы)
  - [Методы прототипов, объекты без свойства `__proto__`](#методы-прототипов-объекты-без-свойства-__proto__)
  - [Общая глава про классы - выпишу только то, что неочевидно](#общая-глава-про-классы---выпишу-только-то-что-неочевидно)
  - [Флаги и дескрипторы свойств](#флаги-и-дескрипторы-свойств)
  - [Proxy и Reflect](#proxy-и-reflect)
    - [proxy-i](#proxy-i)
- [Итерируемые объекты и генераторы](#итерируемые-объекты-и-генераторы)
  - [Итерируемые объекты](#итерируемые-объекты)
    - [iterable](#iterable)
  - [Генераторы](#генераторы)
- [Модули и TypeScript](#модули-и-typescript)
  - [Модули](#модули)
  - [TypeScript за 5 минут](#typescript-за-5-минут)
- [Подборки BFE](#подборки-bfe)
  - [Практика: 5–10 квизов «что выведет код» про промисы, setTimeout и async (BFE.dev)](#практика-510-квизов-что-выведет-код-про-промисы-settimeout-и-async-bfedev)
  - [Практика: ещё 10 квизов BFE на порядок вывода, по 2–3 минуты на каждый](#практика-ещё-10-квизов-bfe-на-порядок-вывода-по-23-минуты-на-каждый)
  - [Практика: 10 квизов BFE на порядок вывода, по 2–3 минуты](#практика-10-квизов-bfe-на-порядок-вывода-по-23-минуты)
- [Подключение скриптов](#подключение-скриптов)
- [`structuredClone()`](#structuredclone)

# Событийный цикл и среда выполнения

## Событийный цикл: микро- и макрозадачи

<https://learn.javascript.ru/event-loop>

macro -> all micro -> render -> macro ...

Макрозадачи (tasks)

- выполнение `<script>` целиком;
- `setTimeout`, `setInterval`;
- пользовательские события: click, keydown, input, scroll и т. д.;
- postMessage, MessageChannel, сообщения от воркеров;
- сетевые колбэки: xhr.onload, WebSocket.onmessage, события IndexedDB;
- в Node: I/O-колбэки, setImmediate.

Микрозадачи

- реакции промисов: .then, .catch, .finally;
- продолжение после await;
- `queueMicrotask`;
- `MutationObserver`;
- в Node: `process.nextTick`. Это отдельная очередь, она выполняется раньше промисов.

Ни то, ни другое: шаг рендеринга

- `requestAnimationFrame` — перед отрисовкой кадра;
- `ResizeObserver`, `IntersectionObserver` — тоже в фазе рендеринга;
- requestIdleCallback — когда браузер простаивает.

**Уточнение о таймерах.** После завершения обычного скрипта браузер исчерпывает очередь микрозадач, включая добавленные во время её обработки. Между двумя задачами браузер может обновить экран. Поэтому регистрация `setTimeout(fn, 0)` и `requestAnimationFrame(draw)` в одном скрипте сама по себе не определяет порядок этих двух колбэков. В HTML порог 4 мс применяется, когда уровень вложенности таймера уже больше пяти и запрошенная задержка меньше 4 мс. [Цикл событий](https://html.spec.whatwg.org/multipage/webappapis.html#event-loop-processing-model) · [Алгоритм таймеров](https://html.spec.whatwg.org/multipage/timers-and-user-prompts.html#timers)

**Кейсы BFE**

### settimeout-iv

<https://bigfrontend.dev/quiz/settimeout-iv>

ERROR - я не понимаю, почему не 5 1 4 2 3

### setTimeout-0ms

<https://bigfrontend.dev/quiz/setTimeout-0ms>

OK - по идее порядок должен быть недетерминирован - я ещё слышал, что минимальное время ожидания 4мс - правда ли это? Или в данном случае таймаут просто задаёт порядок в очереди?

### setTimeout-2

<https://bigfrontend.dev/quiz/setTimeout-2>

OK - код надо читать не жопой...

### setTimeout-III

<https://bigfrontend.dev/quiz/setTimeout-III>

OK - присваивается по адресу сразу?

### requestanimationframe

<https://bigfrontend.dev/quiz/requestanimationframe>

ERROR - дичть какая-то... Вообще, фишка в том, что рендер происходит не всегда, т.к. таймеры новой макрозадачи могут оказаться быстрее, чем 1000 / частоту мс, но в данном случае кадр сильно просрочился, поэтому он точно пойдёт после основной макрозадачи - должно 1 6 3 4 2 5, но, хотя даже браузер выводит так, ответ не принимается. Если сделать 1 6 2 3 4 5, тоже не принимает

## Микрозадачи

<https://learn.javascript.ru/microtask-queue>

В конце цикла обработки микрозадач имеющиеся промисы проверяются на наличие ошибок. Если был rejected-промис, для которого мы не обработали ошибку, кидается событие unhandledrejection.

## JavaScript execution model

<https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Execution_model>

Агент - независимый исполнитель JS кода. Он работает со следующими объектами: куча, очередь задач и стэк вызовов.

Дополнительно агент может работать с одной или несколькими вселенными (лучше буду писать оригинальное realm) - каждая из них репрезентует корневой глобальный объект (Window, Worker и т.п.)

ОХУЕТЬ - JS поддерживает хвостовую рекурсию - достигается это за счёт того, что, если в строгом режиме return с вызовом функции располагается в конце текущей функции, стэковый кадр вызываемой функции замещает текущий, а не ставится сверху

Деление на микро и макрозадачи в общем случае не специфицировано - оно определяется уже HTML-спецификацией. Впрочем, NodeJS и другие Host Environment следуют +- тому же принципу (вроде бы)

В остальном ничего шибко интересного не было. Разве что есть возможность создать кластера агентов, которые будут работать с `SharedArrayBuffer`, дающий доступ к разделяемой памяти - делать так без особой нужды не рекомендуется, а если и делать, то работать с этой памятья через Atomic-операции и следить, чтобы не было дэдлоков

# Промисы и асинхронность

## Async JS: введение, промисы, async/await (MDN)

<https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Async_JS>

Дополнительно прочёл <https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise>

**Уточнение к Promise-executor-II.** Для обычного промиса `p`, созданного через `Promise`, выражение `Promise.resolve(p) === p` истинно. Вызов `Promise.reject(p)` создаёт новый отклонённый промис. Сам `p` становится причиной отказа, даже если он успешно выполнен со значением 7. [Promise.resolve](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/resolve) · [Promise.reject](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/reject)

**Кейсы BFE**

### Promise-executor-IV

<https://bigfrontend.dev/quiz/Promise-executor-IV>

OK - достаточно хитрая таска - держим в голове, что тело нового промиса само по себе синхронно, то есть начинает исполняться в момент создания промиса

### Promise-executor-II

<https://bigfrontend.dev/quiz/Promise-executor-II>

OK - Promise.resolve и Promise.reject могут вернуть исходный объект, тогда как .than, .catch и .finally всегда возвращают новые

## Async/await

<https://learn.javascript.ru/async-await>

**Кейсы BFE**

### async

<https://bigfrontend.dev/quiz/async>

люая async-функция возвращает новый промис из имеющегося, т.к. промис thenable?

### return-await

<https://bigfrontend.dev/quiz/return-await>

OK

### async-await

<https://bigfrontend.dev/quiz/async-await>

OK - помним, что async функция кладёт микрозадачу в момент принятия значения из await

## Цепочки промисов

<https://learn.javascript.ru/promise-chaining>

**Кейсы BFE**

### Promise-Order-III

<https://bigfrontend.dev/quiz/Promise-Order-III>

OK

### promise-order-II

<https://bigfrontend.dev/quiz/promise-order-II>

OK - помнить, что catch/then возвращает новый промис => после одного catch скорее всего новые не отработают

### 4-Promise-then-callbacks-II

<https://bigfrontend.dev/quiz/4-Promise-then-callbacks-II>

OK - помнить, что catch возвращает новый промис

## Promise API

<https://learn.javascript.ru/promise-api>

Вообще ничего нового не было

## Пройти тест по JS + React ещё раз (в чате)

Небольшое уточнение по finally: если нет ошибок, он не прокидывает исходный промис, а возвращает новый с тем же значением

**Пример с finally.** Успешное завершение обработчика сохраняет исходное значение или причину отказа. Если обработчик бросит исключение либо вернёт промис, который отклонится, цепочка получит новую причину отказа. У самого обработчика нет аргументов. [Promise.prototype.finally](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/finally)

```js
const p = Promise.resolve(7);
const q = p.finally(() => 9);
console.log(p === q); // false
q.then(console.log); // 7
```

**Кейсы BFE**

### Promise-prototype-finally

<https://bigfrontend.dev/quiz/Promise-prototype-finally>

OK - Очень хорошая и хитрая задачка - finally НЕ ПРИНИМАЕТ аргументы и возвращает исходный промис во всех случаях, кроме возврата rejected-промиса либо вызова throw, то есть возврат нового fullfilled-промиса ни на что не повлияет

## Практика: реализовать Promise.all (BFE.dev #32)

<https://bigfrontend.dev/problem/implement-Promise-all>

**Кейсы BFE**

### Promise-all

<https://bigfrontend.dev/quiz/Promise-all>

OK - чистые значения автоматически оборачиваются в Promise.resolve?

### Promise-all-II

<https://bigfrontend.dev/quiz/Promise-all-II>

OK

## Практика: реализовать Promise.any без Promise.race, any и await (BFE.dev #34)

<https://bigfrontend.dev/problem/implement-Promise-any>

Помним о `Promise.resolve` - в современном JS сам по себе не используется, но в таких задачах полезен

## Практика: реализовать Promise.allSettled (BFE.dev #33)

<https://bigfrontend.dev/problem/implement-Promise-allSettled>

Чётко выделить лишь iterable можно через for..of - для неинтерируемых объектов он выкинет исключение, тогда как Array.from преобразовал бы их

## Практика: реализовать Promise.race (BFE.dev #35)

<https://bigfrontend.dev/problem/implement-Promise-race>

## AbortController

<https://learn.javascript.ru/fetch-abort>

# Области видимости и функции

## Замыкание

<https://learn.javascript.ru/closure>

Лексическое окружение = объект переменных текущей области видимости + ссылка на внешнее окружение => дерево лексических окружений вплоть до глобального. Если переменной нет в текущей окружении, ищем в окружениях выше по дереву.

Окружение функции создаётся на каждый вызов, но также функция имеет ссылку на окружение, в котором была создана - эта ссылка задаётся единожды при создании функции (логично). Эта ссылка далее берётся как указатель на внешнее окружение при вызове функции

Замыкание - область видимости, имеющая доступ ко внешнему окружению (переменные, функции) - в первую очередь применяется относительно функций

**Кейсы BFE**

### closure-1

<https://bigfrontend.dev/quiz/closure-1>

OK

### block-scope-1

<https://bigfrontend.dev/quiz/block-scope-1>

OK - let в цикле создаёт переменную на каждую итерацию

## var

<https://learn.javascript.ru/var>

var не имеет блочной области видимости - только глоабальная либо функции

=> var всегда инициализирован в рамках одной из этих областей

IIFE - Immediately Invoke of function expression - использовался для симуляции блочной видимости через function expression (сейчас самое близкое - async IIFE)

**Кейсы BFE**

### try-catch

<https://bigfrontend.dev/quiz/try-catch>

OK - по сути задача не про try-catch, а про устаревшую var...

### function

<https://bigfrontend.dev/quiz/function>

OK - опять задача про var. Ну а для функций нам тут важно, что все function declaration на самом деле происходят в начале блока

## Объект функции, NFE

<https://learn.javascript.ru/function-object>

Основные поля объекта функции - name и length. В length входит количество аргументов (без rest-оператора)

Можно задать объекту функции дополнительные поля - это иногда используется как аналог замыканию, однако у такого варианта есть проблема - к этим полям можно получить доступ извне

NFE - Named Function Expression - возможность объявить особое внутреннее имя для function expression, которое позволяет надёжно обращаться к самой этой функции изнутри неё, даже если внешняя ссылка поменялась

**Уточнение к квизу undefined.** В `function f(a, b = 1, c, ...rest) {}` значение `f.length` равно 1. Подсчёт останавливается на первом параметре со значением по умолчанию, поэтому `c` тоже пропускается. Деструктурированный параметр целиком считается за один. [Function.length](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/length)

**Кейсы BFE**

### undefined

<https://bigfrontend.dev/quiz/undefined>

ERROR - ответ для function.length - число её аргументов - в чём вообще суть и почему это в задаче на undefined? Фишка оказалась в том, что в нестрогом режиме undefined считается именем переменной, а func.length - количество обязательных аргументов

## Практика: Event Emitter (Т-Банк)

<https://leetcode.com/problems/event-emitter/>

Лучше всего использовать мапу мап + Symbol через замыкание, а не непосредственно адрес функции

# Обработка исключений

## try / catch / finally

**Кейсы BFE**

### try-catch-finally

<https://bigfrontend.dev/quiz/try-catch-finally>

OK

### try-catch-finally-2

<https://bigfrontend.dev/quiz/try-catch-finally-2>

ERROR - если в finally есть return, то он перезапишет имеющийся уже return, а если в нём прои

# Контекст вызова

## Методы объекта, this

<https://learn.javascript.ru/object-methods>

this определяется вызывающим объектом => если мы "украдём" метод у объекта и вызове как простую функцию, у неё вместо this будет undefined либо Window. Важно и обратное - если мы простую function(){} присвоим в поле объекта, при вызове она будет получать его this

Стрелочные функции не имеют своего this => они наследуют внешний this

**Кейсы BFE**

### this-VII

<https://bigfrontend.dev/quiz/this-VII>

OK

### this-II

<https://bigfrontend.dev/quiz/this-II>

OK

## Reference Type

<https://javascript.info/reference-type>

Странная штука, но фактически можно представить вызов obj.method() как (obj, 'method', true | false)() - последний аргумент говорит, строгий ли режим

## call/apply и декораторы

<https://learn.javascript.ru/call-apply-decorators>

Позволяют вызывать функцию с явно заданным контекстом this (удобно для декораторов)

```js
func.call(context, ...args); // args должен быть итерируемым объектом (либо передаём аругменты явно по одному)
func.apply(context, args); // args должен быть псевдомассивом
```

Надо потренироваться в написании декораторов

**Кейсы BFE**

### Function-call

<https://bigfrontend.dev/quiz/Function-call>

OK

## Привязка контекста, bind

<https://learn.javascript.ru/bind>

Позволяет явно и навсегда зафиксировать контекст функции через экзотический объект

Дополнительно можено зафиксировать аргументы функции (все или лишь некоторую начальную часть)

```js
const bound = f.bind(context, [...args])
```

Тоже надо бы на BFE потренироваться

# Прототипы, классы и свойства объектов

## Прототипное наследование

<https://learn.javascript.ru/prototype-inheritance>

this ВСЕГДА определяется объектом перед точкой по месту вызова (ну либо bind и подобными хаками), поэтому, если мы вызываем метод предка из потомка, то this внутри этого метода будет потомком. С одной стороны из этого следует, что мы можем безопасно менять состояние в методах предка - оно будет меняться у вызывающего потомка - а с другой, мы можем иметь из предка доступ к методам потомка, что нехорошо

for..in перебирает в том числе поля предков, Object.keys/values() и прочие - нет. Все литеральные обьъекты (а на самом деле вообще всё) наследуются от Object.prototype, который даёт ряд встроенных методов вроде toString, hasOwnProperty и пр. - у них стоит флаг enumerable: false, поэтому они в перечисление не попадут ни при каком раскладе

delete может удалять лишь свойства самого объекта - не протипа

**Кейсы BFE**

### Inheritance

<https://bigfrontend.dev/quiz/Inheritance>

OK

## F.prototype

<https://learn.javascript.ru/function-prototype>

Если у объекта функции задано поле prototype, то при вызове new F() объект оттуда будет записан в `__proto__`

По умолчанию prototype равен объекту с полем constructor: F, но соблюдение этого контракта в будущем никак не гарантировано

**Кейсы BFE**

### constructor

<https://bigfrontend.dev/quiz/constructor>

OK - если в конце функции возвращается объект, он будет взять вместо this . Если примитив либо явного return нет, тогда будет взят this

## Встроенные прототипы

<https://learn.javascript.ru/native-prototypes>

У многих встроенных типов есть поле prototype, которое хранит набор методов этого типа и `__proto__`

Несмотря на фразу "всё объект", есть 2 исключения:

1. Примтивные типы оборачиваются во временные объекты лишь при попытке обращения к ним как к объектам
2. null и unedined не имеют `__proto__`

В prototype встроенных объектов можно дописать свои методы, тогда они будут доступны всем объектам этого типа - что удобно, но как по мне, опасно - единственный оправданный кейс - создание полифилов

## Методы прототипов, объекты без свойства `__proto__`

<https://learn.javascript.ru/prototype-methods>

Современные методы для создания объектов:

- Object.create(proto, [descriptors]) - создаёт новый объект с указанным протипом и возможно другими полями из дескриптора
- Object.getPrototypeOf(obj) - получить протип
- Object.setPrototypeOf(obj) - заменить прототип (не рекомендуется делать ради перфоманса - это же относится и к другим способам замены протипы у живого объекта)

`__proto__` специфичное поле (геттер + сеттер), а не непосредственно закрытое свойство `[[prototype]]`

Через .create (да и через F.prototype) можно задать null - тогда объект станет "простейшим" - редкий кейс, когда нам почему-то мешают встроенные методы

## Общая глава про классы - выпишу только то, что неочевидно

<https://learn.javascript.ru/classes>

class - некторая надстройка над концепцией new function - метод constructor записывается в тело функции, а все методы пишутся в F.prototype, за счёт чего работают классы крайне похоже на создание объектов через new function, однако есть несколько отличий, из-за которых нельзя сказать, что это просто синтаксический сахар:

1. Классы всегда в строгом режиме
2. Нельзя вызвать класс без new
3. Методы по умолчанию неперечислимы
4. Есть поля, который можно объявить вне конструктора (может потребоватья полифилл)

Ключевое слово extends указывает в prototype.`[[Prototype]]` прототип родителя (технически в этом случае верно сказать, что Class.prototype.`__proto__` = Parent.prototype, но скорее всего JS внутри работает напрямую с защищённым полем, а не прото). А на самом деле также указывается ещё и Class.`[[Prototype]]` = Parent

Доступ к конструктору родителя через super(), к методам - через super.method(). В конструкторе наследника super() должен быть вызван до первого обращения к this, как как у наследующих классов this сам по себе не создаётся (это следует из особого флага)

Переопределённые поля не используются в родительском конструкторе - так происходит по причине того, что для обычных классов поля инициализируются до конструктора, а для классов-наследников - после вызова super()

super не может работать на чём-то вроде this.`__proto__`.method.call(this), потому что, если у нас цепочка родителей больше 1, произойдёт зацикливание - для решения это проблемы у функций, создаваемых в классах или объектах задаётся особое свойство `[[HomeObject]]`, которое указывает на объект, где функция создана. Это позволяет нам работать обращаться к предкам, оставаясь с одним и тем же this потомка. HomeObject присваивается раз и навсегда, поэтому метод строго привязан к объекту. Работает ТОЛЬКО для function declaration

static перед методом делает его статичным, его this будет сам класс. НЕЛЬЗЯ вызывать у конкретных объектов класса. Из того, как присваивается родитель, следует, что и статические методы наследуются

Приватные поля и методы начинаются с # - попытка доступа к ним снаружи вызовет ошибку, они НЕ НАСЛЕДУЮТСЯ. Вдобавок, это новая фишка языка, для которой часто нужен полифилл.

Гораздо чаще используются защищённые поля - они начинаются с _ - это не механизм языка, а просто соглашение

Без проблем можно наследоваться от встроенных классов. Но при этом надо учитывать, что, хотя встроенные классы тоже строят дерево наследования (все идут к Object), статические методы они друг у друга не наследуют

instanceOf позволяет проверить, является ли объект инстансом класса (включая проверку предков)

Конструкция Object.toString.call(obj) работает иначе, чем obj.toString() - она обращается к полю [Symbol.toStringTag], в котором у объекта написано чаще всего реальное название класса строкой - это более мощный механизм, чем typeof

Примесь - набор методов (класс), который предназначен для использования в других классах. Примесей может быть добавлено много и в других языках (некоторых, вроде Python) это делается через множественное наследование, однако в JS НАСЛЕДОВАНИЕ ЕДИНСТВЕННОЕ, из чего следует, что примеси мы так не подмешаем. Но в действительности делается это достаточно просто - через Object.assign(Class.prototype, Mixin) - ВАЖНО, что это НЕ НАСЛЕДОВАНИЕ - мы просто вливаем в список метода текущего класса нашу примесь. При этом у примеси может быть своя иерархия наследования - за счёт единственного момента записи `[[HomeObject]]` super будет работать

## Флаги и дескрипторы свойств

<https://learn.javascript.ru/property-descriptors>

Любое свойство объекта в действительности представляет собой объект с четырьями полями: value со значением свойства и тремя флагами:

- `writable` - можно ли изменять value
- `enumerable` - будет ли свойтсво перечеслимым в цикле for..in
- `configurable` - можно ли свойство удалить или изменить его флаги
  - Исключение - при `configurable: false` можно измененить `writable` с `true` на `false`

Получаются через `Object.getOwnPropertyDescriptor`, задаётся через `Object.defineProperty`

Есть версии для получения и выставления сразу объекта дескрипторов. Так с их помощью можно скопировать объект вместе с его флагами `Object.defineProperties({}, Object.getOwnPropertyDescriptors(obj))`

Есть ещё три особых метода для работы с флагами и всем объектом целиком:

- `Object.preventExtensions(obj)` - запрет на добавление новых свойств
- `Object.seal(obj)` - запрет на добавление и удаление свойств (configurable: false для всех свойств)
- `Object.freeze(obj)` - seal + запрет на изменение значений свойств (writable: false для всех свойств)

## Proxy и Reflect

<https://learn.javascript.ru/proxy>

`new Proxy(target, handlers)`

target - любой объект

handlers - ловушки вроде get, set, deleteProperty, has и т.д. - описывать их отдельно не буду, лишь отмечу, что для большинства нужно соблюдать требования спецификации по возвращаемым значениям, чтобы они корректно работали с универсальными инструментами языка

Когда мы создали прокси, крайне желательно не оставлять ссылку на оригинальный объект, чтобы не возникло путаницы

Reflect - особый объект, методы которого позволяют обращаться к объекту для различных действий. Методы идентичны ловушкам Proxy, что позволяет нам прозрачно и не заморачиваясь о соблюдении всех контрактов воспроизводить оригинальное поведение

Могут возникнуть сложности с современными типами JS вроде Map, Set, Date и Promise, т.к. они используют особые внутренние слоты - надо дополнительно биндить получаемые методы к оригинальному объекту. То же относится и к классам с приватными полями. Исключениме - объект Array

`const {proxy, revoke} = Proxy.revocable(target, handler)` - позволяет нам получить отключаемый прокси - при вызове revoke из прокси будут удалены все ссылки на оригинальный объект

**Кейсы BFE**

### proxy-i

<https://bigfrontend.dev/quiz/proxy-i>

ERROR - надо почитать про прокси

# Итерируемые объекты и генераторы

## Итерируемые объекты

<https://learn.javascript.ru/iterable>

Самое важное о них написано в блоке про генераторы, тут отмечу важную разницу:

Итерируемый объект - объект, реализующий метод [Symbol.iterator]

Псевдомассив - объект с индексами и свйоством length

Один и тот же объект может быть сразу и итерируемым, и псевдомасиивом, а может и чем-то одним.

По первым можно итерироваться (вот это поворот) через for..of либо распределять их через spread-оператор, а ко вторым обращаться по инденксам и перебирать классическим for, но оба варианта можно привести к традиционному массиву через Array.from

**Кейсы BFE**

### iterable

<https://bigfrontend.dev/quiz/iterable>

OK

## Генераторы

<https://learn.javascript.ru/generators>

<https://learn.javascript.ru/async-iterators-generators>

```js
function* gen() {
  yield 1;
  yield 2;
  ...
  return 10;
}
```

Создаёт генератор - исполнение генератора начинается после первого вызова `.next()` (не после вызова самой gen()). `.next()` возвращает объект `{ value, done: true/false }` - если генератор пройден, будет просто `{ done: true }`

Генератор является итерируемым объектом, а значит с ним можно использовать for..of, spread-оператор и прочее. Важно, что в этих случаях значение у return не будет взято, т.к. у него уже `done: true` - чтобы постоянно не заморачиваться об этом, проще всегда выдавать из генератора следующее значение через yield

Если внутри генератора мы хотим использовать последовательность из другого генератора, то надо вызвать его функцию с `yield*` перед ней - так мы получим композицию генераторов

Генераторы могут также получать значения от вызывающей стороны - если мы в генераторе напишем `const val = yield something;` , то генератор на первом вызове вернёт `something`, а в следующем вызове будет ждать значение - `.next(arg)` - оно будет записано в `val` и может быть дальше использовано. Вместо `.next(arg)` можно вызвать `.throw(err)` - это прокинет в генератор ошибку. Если вызвать просто `.next()`, то в `val` запишется `undefined`

Генераторы могут быть асинхронными: для этого пишем async function* - в теле теперь можно использовать await, а .next() будет возвращать промис. Цикл будет выглядеть как `for async (const val of gen) {...}`

Чтобы сделать объект итерируемым, надо определить ему метод `[Symbol.iterator]()` - он должен возвращать объект с методом next, который должен возвращать такие же объекты, как и генератор. Вместо функции, возвращающей объект, можно объявить метод как генератор: `*[Symbol.iterator]()`

То же и для асинхронных перебираемых объектов - у них символ `[Symbol.asyncIterator]()` - метод next должен стать async. Либо через асинхронный генератор async `*[Symbol.asyncIterator]()`

# Модули и TypeScript

## Модули

<https://learn.javascript.ru/modules>

## TypeScript за 5 минут

<https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes.html>

# Подборки BFE

## Практика: 5–10 квизов «что выведет код» про промисы, setTimeout и async (BFE.dev)

<https://bigfrontend.dev/quiz>

- [Promise-Order-III](#promise-order-iii)
- [promise-order-II](#promise-order-ii)
- [Promise-all](#promise-all)
- [async](#async)
- [settimeout-iv](#settimeout-iv)
- [return-await](#return-await)
- [Promise-all-II](#promise-all-ii)
- [setTimeout-0ms](#settimeout-0ms)
- [setTimeout-2](#settimeout-2)
- [setTimeout-III](#settimeout-iii)

## Практика: ещё 10 квизов BFE на порядок вывода, по 2–3 минуты на каждый

<https://bigfrontend.dev/quiz>

- [try-catch-finally](#try-catch-finally)
- [this-VII](#this-vii)
- [closure-1](#closure-1)
- [Promise-executor-IV](#promise-executor-iv)
- [try-catch](#try-catch)
- [function](#function)
- [undefined](#undefined)
- [requestanimationframe](#requestanimationframe)
- [Function-call](#function-call)
- [Promise-prototype-finally](#promise-prototype-finally)

## Практика: 10 квизов BFE на порядок вывода, по 2–3 минуты

<https://bigfrontend.dev/quiz>

- [try-catch-finally-2](#try-catch-finally-2)
- [Promise-executor-II](#promise-executor-ii)
- [proxy-i](#proxy-i)
- [constructor](#constructor)
- [4-Promise-then-callbacks-II](#4-promise-then-callbacks-ii)
- [async-await](#async-await)
- [this-II](#this-ii)
- [block-scope-1](#block-scope-1)
- [Inheritance](#inheritance)
- [iterable](#iterable)

# Подключение скриптов
Простой скрипт через `<script>`/`<script src>` блокирует загрузку HTML - прежде, чем продолжится отрисовка DOM, он должен загрузиться и выполниться. Из этого следует 2 проблемы:
- Скрипт не будет иметь доступ к DOM-элементам
- Скрипт блокирует показ UI

Исправить это можно двумя атрибутами, которые работают на скриптах с `src`:
- `defer` - начать загрузку скрипта в фоне, исполнение, когда загрузится DOM, но до события `DOMContentLoaded`. Выполняться будут в порядке объявления
- `async` - загружаются и исполняются в фоне независимо от DOM и друг от друга

Если создавать скрипт через JS (`document.createElement('script')`), то он по умолчанию `async`

# `structuredClone()`
Метод из объекта `window`, проводящий глубокое копирование объекта структурным алгоритмом:
- Обходит объект вглубь, запоминая посещённые ссылки (безопасно копирует циклические типы)
- Не копирует функции, DOM-элементы, а также метаданные (запишутся новые) и цепочку прототипов (они останутся теми же самыми)
- Вторым аргументом после объекта можно передать `options: { transfer: [link1, link2] }` - ссылками будут указаны перемещаемые значения - они будут изъяты из оригинального объекта
