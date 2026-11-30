# Алгоритмы

## Содержание

- [Алгоритмы](#алгоритмы)
  - [Содержание](#содержание)
  - [Массивы и хеш-таблицы](#массивы-и-хеш-таблицы)
    - [Two Sum (Т-Банк)](#two-sum-т-банк)
    - [Valid Anagram](#valid-anagram)
    - [Group Anagrams](#group-anagrams)
    - [Top K Frequent Elements](#top-k-frequent-elements)
    - [Roman to Integer (Т-Банк)](#roman-to-integer-т-банк)
    - [Summary Ranges (Т-Банк)](#summary-ranges-т-банк)
    - [Product of Array Except Self](#product-of-array-except-self)
    - [Longest Consecutive Sequence](#longest-consecutive-sequence)
  - [Два указателя](#два-указателя)
    - [Valid Palindrome](#valid-palindrome)
    - [Is Subsequence (Т-Банк)](#is-subsequence-т-банк)
    - [String Compression (Т-Банк)](#string-compression-т-банк)
  - [Два указателя и скользящее окно](#два-указателя-и-скользящее-окно)
    - [3Sum](#3sum)
    - [Container With Most Water](#container-with-most-water)
    - [Best Time to Buy and Sell Stock](#best-time-to-buy-and-sell-stock)
    - [Longest Substring Without Repeating Characters (Т-Банк)](#longest-substring-without-repeating-characters-т-банк)
  - [Скользящее окно и строки](#скользящее-окно-и-строки)
    - [Minimum Difference Between Highest and Lowest of K Scores (Т-Банк)](#minimum-difference-between-highest-and-lowest-of-k-scores-т-банк)
    - [Find the Longest Balanced Substring of a Binary String (Т-Банк)](#find-the-longest-balanced-substring-of-a-binary-string-т-банк)
    - [Longest Repeating Character Replacement](#longest-repeating-character-replacement)
    - [Longest Palindromic Substring (Т-Банк)](#longest-palindromic-substring-т-банк)
  - [Стек](#стек)
    - [Valid Parentheses](#valid-parentheses)
    - [Min Stack (Т-Банк)](#min-stack-т-банк)
    - [Simplify Path (Т-Банк)](#simplify-path-т-банк)
    - [Decode String (Т-Банк)](#decode-string-т-банк)
    - [Daily Temperatures](#daily-temperatures)
  - [Бинарный поиск](#бинарный-поиск)
    - [Binary Search](#binary-search)
    - [Find First and Last Position of Element in Sorted Array (Т-Банк)](#find-first-and-last-position-of-element-in-sorted-array-т-банк)
    - [Find Minimum in Rotated Sorted Array](#find-minimum-in-rotated-sorted-array)
    - [Search in Rotated Sorted Array (Т-Банк)](#search-in-rotated-sorted-array-т-банк)
    - [Koko Eating Bananas: бинарный поиск по ответу](#koko-eating-bananas-бинарный-поиск-по-ответу)
  - [Связные списки](#связные-списки)
    - [Reverse Linked List](#reverse-linked-list)
    - [Merge Two Sorted Lists](#merge-two-sorted-lists)
    - [Linked List Cycle](#linked-list-cycle)
    - [Remove Nth Node From End of List (Т-Банк)](#remove-nth-node-from-end-of-list-т-банк)
  - [Имитация собеса](#имитация-собеса)
    - [Задача 1: medium из пройденных тем, которая давалась труднее всего, 25 мин, вслух, без автодополнения](#задача-1-medium-из-пройденных-тем-которая-давалась-труднее-всего-25-мин-вслух-без-автодополнения)
    - [Задача 2: medium из пройденных тем, 25 мин, вслух, без автодополнения](#задача-2-medium-из-пройденных-тем-25-мин-вслух-без-автодополнения)
    - [Line Reflection (Т-Банк), Premium: по желанию, если есть доступ](#line-reflection-т-банк-premium-по-желанию-если-есть-доступ)
  - [Деревья](#деревья)
    - [Maximum Depth of Binary Tree](#maximum-depth-of-binary-tree)
    - [Invert Binary Tree](#invert-binary-tree)
    - [Same Tree](#same-tree)
    - [Binary Tree Level Order Traversal](#binary-tree-level-order-traversal)
    - [Validate Binary Search Tree](#validate-binary-search-tree)
    - [Lowest Common Ancestor of a Binary Tree](#lowest-common-ancestor-of-a-binary-tree)
  - [Префиксные суммы и окно](#префиксные-суммы-и-окно)
    - [Subarray Sum Equals K](#subarray-sum-equals-k)
    - [Find All Anagrams in a String](#find-all-anagrams-in-a-string)
  - [Графы и матрицы](#графы-и-матрицы)
    - [Flood Fill](#flood-fill)
    - [Number of Islands (Т-Банк)](#number-of-islands-т-банк)
    - [Battleships in a Board (Т-Банк)](#battleships-in-a-board-т-банк)
    - [Rotting Oranges](#rotting-oranges)
  - [Интервалы и бэктрекинг](#интервалы-и-бэктрекинг)
    - [Merge Intervals](#merge-intervals)
    - [Insert Interval](#insert-interval)
    - [Generate Parentheses](#generate-parentheses)
  - [Динамика и повтор](#динамика-и-повтор)
    - [House Robber](#house-robber)
    - [Kth Largest Element in an Array, по желанию](#kth-largest-element-in-an-array-по-желанию)
    - [Повтор: пробежаться по заметкам в колонке H, перерешать 1–2 задачи без подсказок](#повтор-пробежаться-по-заметкам-в-колонке-h-перерешать-12-задачи-без-подсказок)

## Массивы и хеш-таблицы

### Two Sum (Т-Банк)

<https://leetcode.com/problems/two-sum/>

Если решение единственное, можно выйти очень рано

### Valid Anagram

<https://leetcode.com/problems/valid-anagram/>

### Group Anagrams

<https://leetcode.com/problems/group-anagrams/>

Ключи могут быть очень разными. Желательно формировать их эффективно

### Top K Frequent Elements

<https://leetcode.com/problems/top-k-frequent-elements/>

Можно позже изучить quickselect

### Roman to Integer (Т-Банк)

<https://leetcode.com/problems/roman-to-integer/>

### Summary Ranges (Т-Банк)

<https://leetcode.com/problems/summary-ranges/>

### Product of Array Except Self

<https://leetcode.com/problems/product-of-array-except-self/>

Помнить, что префиксы и постфиксы могут быть не только включащими

### Longest Consecutive Sequence

<https://leetcode.com/problems/longest-consecutive-sequence/>

Иногда нам достаточно только set'а

## Два указателя

### Valid Palindrome

<https://leetcode.com/problems/valid-palindrome/>

Могут быть как случаи с указателями в одной строке, так и в нескольких

### Is Subsequence (Т-Банк)

<https://leetcode.com/problems/is-subsequence/>

### String Compression (Т-Банк)

<https://leetcode.com/problems/string-compression/>

Часто указатели - это read/write на одном массиве

## Два указателя и скользящее окно

### 3Sum

<https://leetcode.com/problems/3sum/>

.sort() без компоратора всегда сортирует как строки

Отсортированный массив позволяет автоматически делать многие проверки через сужение

### Container With Most Water

<https://leetcode.com/problems/container-with-most-water/>

Сдвиг меньшей стороны не может ухудшить результат из формулы

Можно скипать все следующие меньше

При равных высотах можно сдвигать обе

### Best Time to Buy and Sell Stock

<https://leetcode.com/problems/best-time-to-buy-and-sell-stock/>

Можно решать через префиксы/постфиксы мин/макс

Можно решать через динамику по алгоритму Кадэйна (фиксируем цену покупки и обновляем, если была цена ниже, также ищем всегда макс. дифф)

По сути можно сказать, что у нас 2 указателя идут слева, хотя явных указателей тут уже даже и нет

### Longest Substring Without Repeating Characters (Т-Банк)

<https://leetcode.com/problems/longest-substring-without-repeating-characters/>

Всегда думать о пороговых случаях (пустая строка и т.п.)

Чётко понимать разницу включённых и невключённых границ

## Скользящее окно и строки

### Minimum Difference Between Highest and Lowest of K Scores (Т-Банк)

<https://leetcode.com/problems/minimum-difference-between-highest-and-lowest-of-k-scores/>

Снова утилизируем сортировку

### Find the Longest Balanced Substring of a Binary String (Т-Банк)

<https://leetcode.com/problems/find-the-longest-balanced-substring-of-a-binary-string/>

### Longest Repeating Character Replacement

<https://leetcode.com/problems/longest-repeating-character-replacement/>

Подсчёт частот с опорой на максимальную частоту в скользящем окне

### Longest Palindromic Substring (Т-Банк)

<https://leetcode.com/problems/longest-palindromic-substring/>

Проверка от каждого символа как центра полиндрома даёт O(n^2), что уже хорошо

Манакер даёт O(n) - его суть в итеративном построении зеркало по самой правой границе палиндромов, но скорее всего такое реаилзовывать не попросят

## Стек

### Valid Parentheses

<https://leetcode.com/problems/valid-parentheses/>

ВНИМАТЕЛЬНО НАДО СМОТРЕТЬ, ЧТО ПИШЕШЬ!!! ПОТОМУЧТО ГЛУПЕЙШИЕ ОШИБКИ - ЯВНО НЕ ЛУЧШЕЕ, ЧТТО СТОИТ ПОКАЗЫВАТЬ

### Min Stack (Т-Банк)

<https://leetcode.com/problems/min-stack/>

Каждая новая нода в стэке может описывать всё состояние стэка с собой и ниже, то есть, для этой задачи, мы можем таким образом хранить минимумы

### Simplify Path (Т-Банк)

<https://leetcode.com/problems/simplify-path/>

Внимательно следим за пороговыми случаями... Опять

### Decode String (Т-Банк)

<https://leetcode.com/problems/decode-string/>

Следим за тем, где у нас let должно быть и за тем, чтобы для внутренних циклов обновлять индексы

### Daily Temperatures

<https://leetcode.com/problems/daily-temperatures/>

Можно решить через постфиксы

Каноничное решение: стэк более холодных дней

## Бинарный поиск

### Binary Search

<https://leetcode.com/problems/binary-search/>

Для включённой правой границы условие <= в вайле + свдиг от мида для обоих сторон, для невключённой - сдвиг от мида только для left, а условие <

### Find First and Last Position of Element in Sorted Array (Т-Банк)

<https://leetcode.com/problems/find-first-and-last-position-of-element-in-sorted-array/>

### Find Minimum in Rotated Sorted Array

<https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/>

Лучше пытаться сводить любую задачу к обычному lowerBound с одним условием. Тогда код будет сильно понятнее. Учитывать, что для задачи, где мы ищем не конкретный элемент, лучше условие < в цикле

### Search in Rotated Sorted Array (Т-Банк)

<https://leetcode.com/problems/search-in-rotated-sorted-array/>

Поиск сдвига + lowerBound - 2 обхода

1 обход: Хотя бы одна половина будет отсортирована (<=). Если таргет лежит в такой половине, сужаем границы до неё, а дальше по сути поиск границы разрыва превращается в обычный бин. поиск (в начале надо проверять mid === target)

### Koko Eating Bananas: бинарный поиск по ответу

<https://leetcode.com/problems/koko-eating-bananas/>

По сути тот же lowerBound с особым предикатом - идём бинарным поиском по возможным ответам и ищем минимальный - ускорить проверку выше O(n) нельзя (

## Связные списки

### Reverse Linked List

<https://leetcode.com/problems/reverse-linked-list/>

Через цикл решается сильно быстрее

### Merge Two Sorted Lists

<https://leetcode.com/problems/merge-two-sorted-lists/>

### Linked List Cycle

<https://leetcode.com/problems/linked-list-cycle/>

Самый простой вариант - маркеры

Другой вариант - через быстрый и меделнный указатели - стартуем с head обоими - двигаемся в начале цикла, дальше проверяем равенство

### Remove Nth Node From End of List (Т-Банк)

<https://leetcode.com/problems/remove-nth-node-from-end-of-list/>

Один обход и n памяти - заполняем массив с индексами

Более умное решение: dummy перед головой, чтобы головая не была особым случаем + 2 указателя с разницей n

## Имитация собеса

### Задача 1: medium из пройденных тем, которая давалась труднее всего, 25 мин, вслух, без автодополнения

Повторить: Search in Rotated Sorted Array (Т-Банк), <https://leetcode.com/problems/search-in-rotated-sorted-array/> — одна из самых трудных для запоминания (отметка от 29.10)

### Задача 2: medium из пройденных тем, 25 мин, вслух, без автодополнения

Хорошая проверочная задача для класса с двумя указателями - <https://leetcode.com/problems/string-compression/>

### Line Reflection (Т-Банк), Premium: по желанию, если есть доступ

<https://leetcode.doocs.org/en/lc/356/#description>

Можно решать совсем в лоб за n^2

Более умное решение строится на том, что такая линия если есть, то лишь одна

Моё первое решение было за n log n: сбор точек в множества по общему y -> сортировка множества, обход от краёв со сравнением с потенциальной линией и ранним выходом

Решение за n базируется на идее, что у точек с мин и макс x должна быть пара, то есть эталонную линию мы вычисляем сразу же, как построили мапу множеств. Дальше просто проходимся по мапе и проверяем, у каждой ли точки есть пара

## Деревья

### Maximum Depth of Binary Tree

<https://leetcode.com/problems/maximum-depth-of-binary-tree/>

### Invert Binary Tree

<https://leetcode.com/problems/invert-binary-tree/>

### Same Tree

<https://leetcode.com/problems/same-tree/>

### Binary Tree Level Order Traversal

<https://leetcode.com/problems/binary-tree-level-order-traversal/>

Можно использовать не только BFS с подсчётом кусков очереди, но и DFS с пометками глубины и левым обходом, а массив использовать как мапу по сути

### Validate Binary Search Tree

<https://leetcode.com/problems/validate-binary-search-tree/>

### Lowest Common Ancestor of a Binary Tree

<https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree/>

## Префиксные суммы и окно

### Subarray Sum Equals K

<https://leetcode.com/problems/subarray-sum-equals-k/>

Не всегда использование префиксных сумм означает, что нам надо хранить их все - иногда достаточно лишь хранить сумму прошедших. Иногда может быть полезна мапа с количеством раз, когда была получена такая сумма. Важный факт о префиксных суммах, что они аккумулируют непрерывную часть массива, из чего вытекает формула: sum(l, r) = pref(r) - pref(l-1), если у нас включающие префиксы

**Пример с нулевой суммой.** Для подсчёта подмассивов с суммой `k` начни с одного пустого префикса с суммой 0. На каждом шаге сначала прибавь к ответу число уже встреченных сумм `prefix − k`, затем учти текущий `prefix`. Проверь на `[0, 0]` при `k = 0`: первый ноль даёт один подмассив, второй — ещё два. Если записать текущую сумму до поиска, подсчитается и пустой отрезок.

### Find All Anagrams in a String

<https://leetcode.com/problems/find-all-anagrams-in-a-string/>

## Графы и матрицы

### Flood Fill

<https://leetcode.com/problems/flood-fill/>

Для корректной работы BFS надо помечать вершины сразу при добавлении в очередь (для DFS желательно тоже, но там из-за стэка это не так страшно)

### Number of Islands (Т-Банк)

<https://leetcode.com/problems/number-of-islands/>

Если хотим оптимизировать через хранение сдвигов координат, то лучше их вынести в константный список снаружи

### Battleships in a Board (Т-Банк)

<https://leetcode.com/problems/battleships-in-a-board/>

Очень элегантно решается исходя из правил расположения кораблей

### Rotting Oranges

<https://leetcode.com/problems/rotting-oranges/>

Держать в голове, что для некоторых случаев нам нужно делать одновременный обход от нескольких вершин

## Интервалы и бэктрекинг

### Merge Intervals

<https://leetcode.com/problems/merge-intervals/>

### Insert Interval

<https://leetcode.com/problems/insert-interval/>

### Generate Parentheses

<https://leetcode.com/problems/generate-parentheses/>

Бэктрекинг - по сути перебор всех вариантов

## Динамика и повтор

### House Robber

<https://leetcode.com/problems/house-robber/>

Базу, базу, базу - надо всегда правильно пределять базу. Ну и шаг

### Kth Largest Element in an Array, по желанию

<https://leetcode.com/problems/kth-largest-element-in-an-array/>

Суть алгоритма - действуем как при quicksort: берём пивот и сортируем элементы относительно него; если по итогу пивот удовлетворяет условию, можем вернуть его (чаще всего это пизиция), если нет - двигаем left либо right (в отличие от quicksort работаем дальше лишь с одной половиной, что уже роднит алгоритм с бин. поиском. Асимптотика представляет собой ряд n + n/2 + n/4 + ... -> n

**Уточнение о сложности.** Quickselect после разбиения продолжает поиск только в части массива с нужным рангом. Ряд `n + n/2 + n/4 + …` описывает удачные разбиения. Случайный выбор опорного элемента даёт ожидаемое время `O(n)`. Если каждый раз отсекать всего один элемент, сумма работ составит `n + (n − 1) + … + 1`, то есть `O(n²)`.

### Повтор: пробежаться по заметкам в колонке H, перерешать 1–2 задачи без подсказок

Повторить: Search in Rotated Sorted Array (Т-Банк), <https://leetcode.com/problems/search-in-rotated-sorted-array/> — одна из самых трудных для запоминания (отметка от 29.10)

<https://leetcode.com/problems/summary-ranges/description/>
