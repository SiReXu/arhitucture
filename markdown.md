```
Вариант 1

## Задача 1

Дано: $(X < 1) \vee \overline{(X > 4)} \vee (X > 3)$, при $X = 1$.

**Решение:**

- $X < 1 \Rightarrow 1 < 1 \Rightarrow \text{ложь}$;
- $X > 4 \Rightarrow 1 > 4 \Rightarrow \text{ложь}$;
- $\overline{(X > 4)} \Rightarrow \text{истина}$;
- $X > 3 \Rightarrow 1 > 3 \Rightarrow \text{ложь}$;
- $\text{ложь} \vee \text{истина} \vee \text{ложь} = \text{истина}$.

**Ответ: 1 (истина).**

Задание 2

Если в параллелограмме не все углы прямые или не все стороны равны между собой то этот параллелограмм не прямоугольник и не ромб

Пусть A все углы прямые, B все стороны равны

F = (¬A ∨ ¬B) → (¬A ∧ ¬B)

Таблица истинности

| A | B | ¬A | ¬B | ¬A ∨ ¬B | ¬A ∧ ¬B | F |
|   |   |    |    |         |         |   |
| 0 | 0 | 1  | 1  | 1       | 1       | 1 |
| 0 | 1 | 1  | 0  | 1       | 0       | 0 |
| 1 | 0 | 0  | 1  | 1       | 0       | 0 |
| 1 | 1 | 0  | 0  | 0       | 0       | 1 |

Решение

F = ¬(¬A ∨ ¬B) ∨ (¬A ∧ ¬B) = (A ∧ B) ∨ (¬A ∧ ¬B) = A ↔ B

Ответ F = A ↔ B не всегда истинно (ложно при A = 0, B = 1 и при A = 1, B = 0)

Задание 3

F = (X ∨ ¬Y ∨ Z) ∧ ((X → ¬Y) ∨ ¬Z)

Таблица истинности

| X | Y | Z | ¬Y | ¬Z | X ∨ ¬Y ∨ Z | X → ¬Y | (X → ¬Y) ∨ ¬Z | F |
|   |   |   |    |    |            |        |               |   |
| 0 | 0 | 0 | 1  | 1  | 1          | 1      | 1             | 1 |
| 0 | 0 | 1 | 1  | 0  | 1          | 1      | 1             | 1 |
| 0 | 1 | 0 | 0  | 1  | 0          | 1      | 1             | 0 |
| 0 | 1 | 1 | 0  | 0  | 1          | 1      | 1             | 1 |
| 1 | 0 | 0 | 1  | 1  | 1          | 1      | 1             | 1 |
| 1 | 0 | 1 | 1  | 0  | 1          | 1      | 1             | 1 |
| 1 | 1 | 0 | 0  | 1  | 1          | 0      | 1             | 1 |
| 1 | 1 | 1 | 0  | 0  | 1          | 0      | 0             | 0 |

Решение

X → ¬Y = ¬X ∨ ¬Y

F = (X ∨ ¬Y ∨ Z) ∧ (¬X ∨ ¬Y ∨ ¬Z)

Ответ F не тождественно истинна, F = 0 при (X, Y, Z) = (0, 1, 0) и (1, 1, 1)

Задание 4

F = ¬(A ∧ ¬B) ↔ (B ∨ ¬A)

Таблица истинности

| A | B | ¬B | A ∧ ¬B | ¬(A ∧ ¬B) | ¬A | B ∨ ¬A | F |
|   |   |    |        |           |    |        |   |
| 0 | 0 | 1  | 0      | 1         | 1  | 1      | 1 |
| 0 | 1 | 0  | 0      | 1         | 1  | 1      | 1 |
| 1 | 0 | 1  | 1      | 0         | 0  | 0      | 1 |
| 1 | 1 | 0  | 0      | 1         | 0  | 1      | 1 |

Решение

¬(A ∧ ¬B) = ¬A ∨ B

F = (¬A ∨ B) ↔ (B ∨ ¬A) = 1

Ответ F тождественно истинна

Задание 5

F = ((X → Y) ∧ (Y → X)) → (X ∨ Y)

Таблица истинности

| X | Y | X → Y | Y → X | (X → Y) ∧ (Y → X) | X ∨ Y | F |
|   |   |       |       |                   |       |   |
| 0 | 0 | 1     | 1     | 1                 | 0     | 0 |
| 0 | 1 | 1     | 0     | 0                 | 1     | 1 |
| 1 | 0 | 0     | 1     | 0                 | 1     | 1 |
| 1 | 1 | 1     | 1     | 1                 | 1     | 1 |

Решение

(X → Y) ∧ (Y → X) = X ↔ Y

F = (X ↔ Y) → (X ∨ Y) = ¬(X ↔ Y) ∨ X ∨ Y = (X ∧ ¬Y) ∨ (¬X ∧ Y) ∨ X ∨ Y = X ∨ Y

Ответ F = X ∨ Y F = 0 только при X = 0 Y = 0
``` Я знаю, его нету, он сидит Оси вка, я его зову, зову, зову, зову, зову, я сказал, типа, заходит, все тебе будет я понял. Прямо сейчас этот рагаты сидит с демкой Horizona, greshu. Я должен заместитель губернатора. Зачем? Знаете, с ним, как вам по десяти бальнем шкале? Ну, знаешь, стандартный разные. Я запомнил, я передам то, что ужасно надо будет. Я знаю, что я так переделал полностью. Я три дня назад сюда заходил 46. один два хуй знает, могут стол украсти вас отсюда, не вас стол мне сказали What on a taking to government pizza drug s drugs pretryaться мерt nas fusi nos spawn, she show shebaнsity mogs u тебя stopis bashronnik hedens ne b shorka to planiкси, ca. Those are typ sidit, a huge. Psetty normally Sam, Ish. No, Pritness to Umash, no she moжed. Harry thread? I shuddly ataw. Nope typast. I's doing predmetods it, newnew gentle atтаl. At chamous, bill, cirpastroch. Razну, blad, poke, blah humited. It plays. I hope you sneak. I smog down. She'd miniali. I never clear. More snoscoding. Show. Strash greed. A down, does pizdid? I never sodnick. Zip. I poke. Allo, apes a fuй so s hin, horaizen. Reducts, udality. Proversity filae privilege, so I kuda nada persist, kuda. Slaval Jarik odium levit John odium. Levit Johns pit ne ps nedavs, no, most probshiba levi moge, on spit John, cipa, cipa, cipa, cipa, spacipas na magsie, netu wish u rt rhusta ne stoyal s cod blidrony stal baf usk. Nobony ne znity fight, I spinu за VPN to mog. I never, she scal. Discord. It's a pop, I'matis.