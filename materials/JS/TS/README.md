# TypeScript
TypeScript is the modification of JavaScript which protects us from most of of type bugs.

- [TypeScript](#typescript)
- [Cheat sheet](#cheat-sheet)
  - [Installation and basic using](#installation-and-basic-using)
  - [Primitive types](#primitive-types)
  - [Link types](#link-types)
    - [Functions](#functions)
  - [DOM-object](#dom-object)
- [Утилилатрные типы](#утилилатрные-типы)
  - [`Awaited<T>`](#awaitedt)
  - [`Partial<T>`/`Required<T>`](#partialtrequiredt)
  - [`Readonly<T>`](#readonlyt)
  - [`Record<Keys, T>`](#recordkeys-t)
  - [`Pick<T, Keys>`/`Omit<T, Keys>`](#pickt-keysomitt-keys)
  - [`Exclude<UnionT, ExcludingUnion>`/`Extract<UnionT, ExtractingUnion>`](#excludeuniont-excludingunionextractuniont-extractingunion)
  - [`NonNullable<T>`](#nonnullablet)
  - [`Parameters<FuncT>`/`ConstructorParamters<FuncT>`](#parametersfunctconstructorparamtersfunct)
  - [`ReturnType<FuncT>`](#returntypefunct)
  - [`InstanceType<T>`](#instancetypet)
  - [`NoInfer<T>`](#noinfert)
  - [`ThisParameterType<T>`](#thisparametertypet)
  - [`OmitThisParameter<T>`](#omitthisparametert)
  - [`ThisType<T>`](#thistypet)
- [Литералы](#литералы)
- [Narrowing](#narrowing)
- [Индексный доступ](#индексный-доступ)
- [Дженерики](#дженерики)
  - [Ковариация и контрвариация](#ковариация-и-контрвариация)
- [Условные типы](#условные-типы)
- [Маппинг типов](#маппинг-типов)
- [Реальный пример](#реальный-пример)
- [Струтурность](#струтурность)

# Cheat sheet
![](./cheat_sheet.png)

*[Article](https://habr.com/ru/articles/663964/)*

## Installation and basic using
```bash
npm i -g typescript

tsc file.ts # compile TS file to JS with the same name
tsc file.ts -w # Compile file weather it is changed

# In working folder
tsc --init # Create file tsconfig.json (with big description)
tsc [-w] # Run compiler using config file
```

`tsc` will compile file even though it contains red errors. So, all error messages only can attract attention.

## Primitive types
Simple types: `string`, `number`, `bigInt`, `boolean`, `undefined`, `null`, `symbol`

`any` is a specific type primitive which allow use any type (aka simple JS)

**Variable cannot change its type after declaration**

```ts
var name1: type;
var name2: type1 | type2; // this var can contain either type1 value either type2
```

## Link types
Link types: array, `object`, functions, etc.

Arrays:
```ts
var intArr: number[];
var boolStrArr: (boolean | string)[];
var objArr: object[]; // Any object with any signature can be in arr
```

In TS we can declare **tuples**. It's array with fixed length and type for all cells:
```ts
var t: [boolean | number, string] = [1, 'Foo'];
t[0] = true; // OK
t[0] = '1'; // ERROR
t.push('5'); // Will work, but is's a bad practice
```

Objects in TS must have implementation for all their fields. We can declare object in implementation moment or create the interface:
```ts
var car: {
  name: string;
  velocity: number;
} = {
  name: "One",
  velocity: 100
};

// OR

interface Car {
  name: string;
  velocity: number;
}

var car1: Car = {
  name: "One",
  velocity: 100
};
```

### Functions
Functions' types can be declared by classical standard or using arrow. 

For function we can declare args types and return type (*also TS can detect these types automatically*)

Return type `void` means that function returns nothing

`?` after arg name means that this argument can be excluded

Example
```ts
function sayHi(name: string): string {
  return `Hi, ${name}`;
}

var goodBye = (name: string): string => `Goodbye, ${name}`;

interface HiBye {
  // In declarations we need to name args, but their names aren't important
  hiFunc(nameArg: string): string,
  byeFunc : (otherNameArg: string) => string
}

var hiByeObj : HiBye = {
  hiFunc: sayHi,
  byeFunc: goodBye
}

console.log(hiByeObj.hiFunc('Kirill')); // "Hi, Kirill"
console.log(hiByeObj.byeFunc('Den')); // "Goodbye, Den"

// Also we can implement function after declaration using the same signature
hiByeObj.byeFunc = (name) => "BYYYE"

console.log(hiByeObj.byeFunc('Den')); // "BYYYE"
```

---

We can give special names to complex types:
```ts
type ownType = number | string;
var v: ownType;
v = 5; // OK
v = 'five'; // OK
v = true; // ERROR

// Also we can use type instead of interface
type CarType = {
  name: string;
  velocity: number;
}
```

## DOM-object
TS doesn't know information about real DOM (only types).

So, we need to use `!` after function to mark that return type cannot be `null` and `as type` after function to say that return type will `type`.

# Утилилатрные типы
Позволяют упростить жизнь во множестве аспектов

## `Awaited<T>`
Извлекает изначения из промисов, в том числе рекурсивно

```ts
type A = Awaited<Promise<string>>;
// type A = string
 
type B = Awaited<Promise<Promise<number>>>;
// type B = number
 
type C = Awaited<boolean | Promise<number>>;
// type C = number | boolean
```

## `Partial<T>`/`Required<T>`
Делает все поля опциональными
- `Required<T>` делает обратное - все поля - обязательные

## `Readonly<T>`
Помечает все поля неизменяемыми через присвание (через флаг readonly) - для реальной защиты желательно ещё добавить `Object.freeze`

## `Record<Keys, T>`
Конструирует объект с ключами `K`, значения которых - `T`

```ts
type CatName = "miffy" | "boris" | "mordred";
 
interface CatInfo {
  age: number;
  breed: string;
}
 
const cats: Record<CatName, CatInfo> = {
  miffy: { age: 10, breed: "Persian" },
  boris: { age: 5, breed: "Maine Coon" },
  mordred: { age: 16, breed: "British Shorthair" },
};
```

## `Pick<T, Keys>`/`Omit<T, Keys>`
Делает новый тип из полей `Keys` типа `T`
- `Omit` делает тип из всех полей, кроме `Keys`

```ts
interface Todo {
  title: string;
  description: string;
  completed: boolean;
}
 
type TodoPreview = Pick<Todo, "title" | "completed">;
 
const todo: TodoPreview = {
  title: "Clean room",
  completed: false,
};
```

## `Exclude<UnionT, ExcludingUnion>`/`Extract<UnionT, ExtractingUnion>`
Исключает из union-типа `UnionT` все варианты, подпадающие под `ExcludingUnion`

*Самый наглядный пример - с `Shape` и `T3`:*
```ts
type T0 = Exclude<"a" | "b" | "c", "a">;
// type T0 = "b" | "c"

type T1 = Exclude<"a" | "b" | "c", "a" | "b">;     
// type T1 = "c"

type T2 = Exclude<string | number | (() => void), Function>;
// type T2 = string | number
 
type Shape =
  | { kind: "circle"; radius: number }
  | { kind: "square"; x: number }
  | { kind: "triangle"; x: number; y: number };
 
type T3 = Exclude<Shape, { kind: "circle" }>  
// type T3 = {
//     kind: "square";
//     x: number;
// } | {
//     kind: "triangle";
//     x: number;
//     y: number;
// }
```

`Extract<UnionT, ExtractingUnion>`, наоборот, берёт из первого типа все варианты, применимые ко второму

```ts
type T0 = Extract<"a" | "b" | "c", "a" | "f">;     
// type T0 = "a"

type T1 = Extract<string | number | (() => void), Function>;
// type T1 = () => void
 
type Shape =
  | { kind: "circle"; radius: number }
  | { kind: "square"; x: number }
  | { kind: "triangle"; x: number; y: number };
 
type T2 = Extract<Shape, { kind: "circle" }>    
// type T2 = {
//     kind: "circle";
//     radius: number;
// }
```

## `NonNullable<T>`
Исключает из union-типа `null` и `undefined`

## `Parameters<FuncT>`/`ConstructorParamters<FuncT>`
Возвращает кортеж из типов аргументов функции типа `FuncT`
- `ConstructorParameters` работает также, но лишь для конструкторов

## `ReturnType<FuncT>`
Тип возвращаемого функцией с типом `FuncT` значения

## `InstanceType<T>`
Возвращает тип, который является возвращаемым типом функции-конструктора типа `T` (звучит заморочно и на практике используется нечасто - для классов например)

## `NoInfer<T>`
Блокирует вывод содержащегося типа на основании этого параметра. Говоря иначе, возвращает тот же самый тип

```ts
function createStreetLight<C extends string>(
  colors: C[],
  defaultColor?: NoInfer<C>,
) {
  // ...
}
createStreetLight(["red", "yellow", "green"], "red");  // OK - тип C: 'red' | 'yellow' | 'green'
createStreetLight(["red", "yellow", "green"], "blue");  // Error - если бы не было NoInfer, то тип бы расширился ещё и значением `blue`
```

## `ThisParameterType<T>`
Возвращает тип `this` для значения типа `T` (часто функция)

Полезно для `.call`, `.apply` и прочих, т.к. позволяет указать, какой объект им подходит в качестве контекста:
```ts
function toHex(this: Number) {
  return this.toString(16);
}
 
function numberToString(n: ThisParameterType<typeof toHex>) {
  return toHex.apply(n);
}
```

## `OmitThisParameter<T>`
Наоборот, исключает `this` из типа. Полезно маркировать этим "украденные" функции

## `ThisType<T>`
Возвращает объект с `this: T`

Немного сложный пример для осознания, но вроде бы мы здесь за счёт `ThisType<D & M>` имеем доступ к координатам:
```ts
type ObjectDescriptor<D, M> = {
  data?: D;
  methods?: M & ThisType<D & M>; // Type of 'this' in methods is D & M
};
 
function makeObject<D, M>(desc: ObjectDescriptor<D, M>): D & M {
  let data: object = desc.data || {};
  let methods: object = desc.methods || {};
  return { ...data, ...methods } as D & M;
}
 
let obj = makeObject({
  data: { x: 0, y: 0 },
  methods: {
    moveBy(dx: number, dy: number) {
      this.x += dx; // Strongly typed this
      this.y += dy; // Strongly typed this
    },
  },
});
 
obj.x = 10;
obj.y = 20;
obj.moveBy(5, 5);
```

Для работы нужно включить `noImplicitThis`

# Литералы
Можно конструировать литералы из строк с `${}`, а ещё можно менять их через утилиты `Uppercase`, `Lowercase`, `Capitalize`, `Uncapitalize`

# Narrowing
Просто ссылка на [сурс доки](https://www.typescriptlang.org/docs/handbook/2/narrowing.html#the-never-type), т.к. эту тему помню слишком хорошо

Отдельно отмечу лишь, что фишка проверки обработки всех вариантов типа через `never` в конце - крутая

# Индексный доступ
Мы можем брать тип поля через доступ к типу по индексу:
```ts
type Person = { age: number; name: string; alive: boolean };
type Age = Person["age"];
// type Age = number
```

Также можно указывать union-индексы, получим union-результат:
```ts
type I1 = Person["age" | "name"];
// type I1 = string | number
 
type I2 = Person[keyof Person];
// type I2 = string | number | boolean
 
type AliveOrName = "alive" | "name";
type I3 = Person[AliveOrName];
// type I3 = string | boolean
```

Для доступа к типу элемента массива надо использовать индекс `number`

НЕЛЬЗЯ ПРОВОДИТЬ ДОСТУП ПО ЗНАЧЕНИЯМ ПРЕМЕННЫХ (что логично - TS об этих значениях наверняка знать не может)

# Дженерики
К тому, что написано выше, можно добавить:
- `extends` позволяет задать правила дженерика (нижнюю границу общности)
- `=` позволяет задать дэфолтное значение (если указан `extends`, дэфолтное значение должно его удовлетворять)

## Ковариация и контрвариация
**Ковариация** говорит нам о том, что типы `Type<T>` и `Type<U>` относятся друг к другу также, как тип `T` к типу `U`
```ts
// Cat extends Animal

interface Producer<T> {
  make(): T;
}

let animalProducer: Producer<Animal> = {
  make: () => animal
}
let catProducer: Producer<Cat> = {
  make: () => cat
}

animalProducer = catProducer // Продюсер кота возвращает в том числе и животное
```

**Контрвариация** - обратное отношение - тип `Type<T>` относится к `Type<U>` также, как `U` к `T`. Тут примером будет тип-консьюмер:
```ts
// Cat extends Animal

interface Consumer<T> {
  consume: (arg: T) => void;
}

let catConsumer: Consumer<Cat> = {
  consume: (cat) => { /* ... */ };
}

let animalConsumer: Consumer<Animal> = {
  consume: (animal) => { /* ... */ };
}

catConsumer = animalConsumer // Консьюмер животного сможет целиком "потребить" кота
```

Зачем об этом написано вообще? В обычных типах мы легко можем определить вариантность по структуре типа, что также легко делает и компилятор, однако для сложных, особенно рекурсивных типов, это бывает не всегда возможно, мы можем облегчить компилятору работу, а себе жизнь, если явно укажем вариантность:
- `out T` - принимаются ковариантные типы
- `in T` - принимаются контрвариантные типы
```ts
type NodeBox<T> = { value: T; visit: Visitor<T> }
type Visitor<T> = (node: Children<T[]>) => void
type Children<T> = { next: NodeBox<T[]> }

declare const narrow: NodeBox<string>
const wide: NodeBox<unknown> = narrow // TypeScript пропускает, хотя по сути это ошибка
// Если пропишем NodeBox<in out T>, тогда компилятор уже выдаст ошибку
```

# Условные типы
Структура очень проста `U extends T ? Type1 : Type2` - если `U` применим к `T`, значит возвращаем тип `Type1`, иначе `Type2`

Наприме, утилита для получения типа массива, если это массив:
```ts
type Flatten<T> = T extends any[] ? T[number] : T;
 
// Extracts out the element type.
type Str = Flatten<string[]>;
// type Str = string
 
// Leaves the type alone.
type Num = Flatten<number>;  
// type Num = number
```

В более сложных примерах может быть полезно использовать встроенные в условие вывод при помощи `infer` - фактически это позволяет нам на ходу объявить новый дженерик-тип:
```ts
type GetReturnType<Type> = Type extends (...args: never[]) => infer Return
  ? Return
  : never;
 
type Num = GetReturnType<() => number>;
// type Num = number
 
type Str = GetReturnType<(x: string) => string>;
// type Str = string
 
type Bools = GetReturnType<(a: boolean, b: boolean) => boolean[]>;   
// type Bools = boolean[]
```
А `Flatten` можно переписать так:
```ts
type Flatten<T> = T extends Array<infer Item> ? Item : T
```

Условные типы дестрибутивны относительно дженерик union-типов:
```ts
type ArrayOf<T> = T extends any ? T[] : never
type Arr = ArrayOf<string | number>
// type Arr = string[] | number[]

// То есть условный тип применяется ко всем элементам union'а - обычные дженерики работают иначе
type ArrayOf2<T> = T[]
type Arr2 = ArrayOf2<string | number>
// type Arr2 = (string | number)[]

// Однако можно это поведение условных типов отменить
type ArrayOf<T> = [T] extends [any] ? T[] : never
type Arr3 = ArrayOf<string | number>
// type Arr3 = (string | number)[]
```

# Маппинг типов
Позволяет нам пройтись по всему множеству ключей и задать для них определение типа:
```ts
// Любой ключ, может стать флагом либо лошадью
type OnlyBoolsAndHorses = {
  [key: string]: boolean | Horse;
};
```
Часто используется с `keyof`:
```ts
// Делаем флаги для всех полей
type OptionsFlags<Type> = {
  [Property in keyof Type]: boolean;
};

type Features = {
  darkMode: () => void;
  newUserProfile: () => void;
};
 
type FeatureOptions = OptionsFlags<Features>;
// type FeatureOptions = {
//     darkMode: boolean;
//     newUserProfile: boolean;
// }
```

Есть 2 модификатора: `readonly` и `?` - первый отвечает за возможность присваивания, второй - за опциональность. Перед ними ставится `+` для добавления и `-` для убирания:
```ts
type CreateMutable<Type> = {
  -readonly [Property in keyof Type]: Type[Property];
};
 
type LockedAccount = {
  readonly id: string;
  readonly name: string;
};
 
type UnlockedAccount = CreateMutable<LockedAccount>;       
// type UnlockedAccount = {
//     id: string;
//     name: string;
// }
```
```ts
type Concrete<Type> = {
  [Property in keyof Type]-?: Type[Property];
};
 
type MaybeUser = {
  id: string;
  name?: string;
  age?: number;
};
 
type User = Concrete<MaybeUser>;
// type User = {
//     id: string;
//     name: string;
//     age: number;
// }
```

Также можно провести над ключами дополнительное отображение в нужный тип через `as`:
```ts
type MappedTypeWithNewProperties<Type> = {
    [K in keyof Type as NewKeyType<K>]: Type[K]
}
```
Из записи может возникнуть некоторая путаница, но `K` внутри `[]` - это изначальные ключи итерирования, а вот уже за `:` - новые ключи, полученные через отображение `as`

Например, для построения новых ключей
```ts
type Getters<Type> = {
    [Property in keyof Type as `get${Capitalize<string & Property>}`]: () => Type[Property]
};
 
interface Person {
    name: string;
    age: number;
    location: string;
}
 
type LazyPerson = Getters<Person>;
// type LazyPerson = {
//     getName: () => string;
//     getAge: () => number;
//     getLocation: () => string;
// }
```

Можно передать union как параметр, тогда через `T in Types` будем итерироваться по его вариантам

При получении `never` в одной из итераций она не будет взята

# Реальный пример
Примеы выше выглядели несколько искуственно - что-то более практически полезное начинается, когда мы совмещаем маппинг с условными типами.

Вот реальный пример из практики, где я выводил из JSON'а переводов все возможные ключи для получения строк перевода. Здесь также были использованы индексный доступ и конструирование литералов:
```ts
// Конструирует строки из ключей
export type Join<K, P> = K extends string | number
  ? P extends string
    ? `${K}.${P}`
    : `${K}`
  : never;

// Идём до максимальной глубины ключей, а затем на обратном пути приклеиваем выше идующий ключ
export type DeepestPaths<T> = T extends object
  ? {
      [K in keyof T]-?: K extends string | number
        ? Join<K, DeepestPaths<T[K]>>
        : never;
    }[keyof T] // Индексное "распрямление" (что-то вроде flatten)
  : -1;
```

# Струтурность
Несмотря на структурную типизацию, при объявлении типа туда нельзя передать лишние поля