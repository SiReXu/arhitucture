# Домашнее задание № 2 — вариант 1

## Задание 1.


$$
f(x,y,z)=((x\to z)\lor \neg y)\to \neg x.
$$



$$
a\to b=\neg a\lor b.
$$


$$
\begin{aligned}
f(x,y,z)
&=\neg((x\to z)\lor\neg y)\lor\neg x\\
&=\neg((\neg x\lor z)\lor\neg y)\lor\neg x\\
&=(x\land\neg z\land y)\lor\neg x\\
&=\neg x\lor(y\land\neg z).
\end{aligned}
$$

Таблица истинности:

| x | y | z | x → z | ¬y | (x → z) ∨ ¬y | ¬x | f(x,y,z) |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 0 | 0 | 0 | 1 | 1 | 1 | 1 | **1** |
| 0 | 0 | 1 | 1 | 1 | 1 | 1 | **1** |
| 0 | 1 | 0 | 1 | 0 | 1 | 1 | **1** |
| 0 | 1 | 1 | 1 | 0 | 1 | 1 | **1** |
| 1 | 0 | 0 | 0 | 1 | 1 | 0 | **0** |
| 1 | 0 | 1 | 1 | 1 | 1 | 0 | **0** |
| 1 | 1 | 0 | 0 | 0 | 0 | 0 | **1** |
| 1 | 1 | 1 | 1 | 0 | 1 | 0 | **0** |

**Ответ:** вектор значений функции в указанном порядке наборов аргументов:

$$
(1,1,1,1,0,0,1,0).
$$



## Задание 2.

Проверить:

$$
(x\to y)\lor z=(x\lor z)\to(y\lor z).
$$


$$
(x\to y)\lor z
=(\neg x\lor y)\lor z
=\neg x\lor y\lor z.
$$


$$
\begin{aligned}
(x\lor z)\to(y\lor z)
&=\neg(x\lor z)\lor(y\lor z)\\
&=(\neg x\land\neg z)\lor y\lor z\\
&=\neg x\lor y\lor z.
\end{aligned}
$$


$$
\boxed{(x\to y)\lor z=(x\lor z)\to(y\lor z)}.
$$

**Ответ:** равенство справедливо при любых значениях `x`, `y` и `z`.



## Задание 3.


$$
S=\{x\land y\lor\neg y\land z,\ 0,\ 1\}.
$$

$$
g(x,y,z)=(x\land y)\lor(\neg y\land z).
$$

$$
\begin{aligned}
g(0,y,1)
&=(0\land y)\lor(\neg y\land1)\\
&=0\lor\neg y\\
&=\neg y.
\end{aligned}
$$

$$
\begin{aligned}
g(x,y,0)
&=(x\land y)\lor(\neg y\land0)\\
&=x\land y.
\end{aligned}
$$


**Ответ:** система

$$
\boxed{S=\{x\land y\lor\neg y\land z,\ 0,\ 1\}}
$$




## Задание 4.


$$
F=(x\land y\lor\neg z\land\neg x)\land(\neg x\lor y).
$$


$$
\begin{aligned}
F
&=(xy\lor\neg z\neg x)(\neg x\lor y)\\
&=xy\neg x\lor xyy\lor\neg z\neg x\neg x
  \lor\neg z\neg x y\\
&=0\lor xy\lor\neg z\neg x\lor\neg z\neg x y\\
&=xy\lor\neg z\neg x.
\end{aligned}
$$


$$
\boxed{F=(x\land y)\lor(\neg x\land\neg z)}.
$$

```text
       ┌───[ x ]───[ y ]────┐
Вход ──┤                    ├── Выход
       └───[/x ]───[/z ]────┘
```


**Ответ:** релейно-контактная схема реализует функцию

$$
\boxed{F=xy\lor\neg x\neg z}.
$$



`