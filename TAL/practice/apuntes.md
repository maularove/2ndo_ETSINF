# 📘 Teoría de Autómatas y Lenguajes Formales — Prácticas (Mathematica)

> Apuntes de las prácticas 1 a 4: palabras y lenguajes, autómatas finitos, *pattern matching* con AFN y con autómata diccionario.

---

## 📑 Índice

1. [Mathematica: lo básico](#1-mathematica-lo-básico)
2. [Práctica 1 — Palabras y lenguajes](#2-práctica-1--palabras-y-lenguajes)
3. [Práctica 2 — Autómatas finitos](#3-práctica-2--autómatas-finitos)
4. [Práctica 3 — Árbol aceptor de prefijos y AFN](#4-práctica-3--árbol-aceptor-de-prefijos-y-afn)
5. [Práctica 4 — Autómata diccionario](#5-práctica-4--autómata-diccionario)
6. [Resumen y errores típicos](#6-resumen-y-errores-típicos)

---

## 1. Mathematica: lo básico

### Reglas del entorno
- Distingue **mayúsculas/minúsculas** (`Lista` ≠ `lista`).
- Se ejecuta una celda con **Shift + Intro**.
- Para interrumpir un bucle infinito: **Alt + .** (si falla: *Evaluation → Quit Kernel*).
- Ayuda de un comando: `?Nombre` (o `?Nom*`).

### Listas
Las listas van entre llaves: `l = {a, b, {c, d}}`. Elemento `i`-ésimo: `l[[i]]` (empieza en **1**). Pueden ser heterogéneas.

Lista aleatoria: `Table[Random[Integer, {1, 9}], {i, 20}]`

| Función | Qué hace |
|---|---|
| `Length[l]` | Longitud |
| `Join[l1, l2]` | Concatena |
| `Union[l1, l2]` | Unión **sin repetidos y ordenada** |
| `Intersection[l1, l2]` | Elementos comunes |
| `Complement[l1, l2]` | Elementos de `l1` que no están en `l2` |
| `Sort[l]` | Ordena (no modifica `l`) |
| `Reverse[l]` | Reverso |
| `RotateRight[l]` / `RotateLeft[l]` | Rota una posición |
| `First[l]` / `Rest[l]` | Primer elemento / lista sin el primero |
| `Take[l, n]` | Primeros `n` elementos (`Take[l,-n]` últimos `n`; `Take[l,{i,j}]` del `i` al `j`) |
| `Drop[l, n]` | Quita los primeros `n` (`Drop[l,-1]` quita el último) |
| `Append[l, x]` / `Prepend[l, x]` | Añade al final / al principio (**no** actualiza `l`) |
| `AppendTo[l, x]` / `PrependTo[l, x]` | Igual, pero **sí** actualiza `l` |
| `Position[l, x]` | Posiciones de `x` en `l` |
| `MemberQ[l, x]` | ¿`x` pertenece a `l`? |
| `Count[l, x]` | Nº de veces que aparece `x` |
| `DeleteDuplicates[l]` | Quita repetidos **sin reordenar** |
| `Flatten[l, 1]` | Aplana un nivel |
| `Select[l, f]` | Elementos que cumplen `f` |
| `Cases[l, patrón]` | Elementos que encajan con el patrón |

> ⚠️ Salvo `AppendTo` y `PrependTo`, **ninguna función modifica la lista**: hay que asignar el resultado a una variable.

### `Cases` y patrones
`_` significa "cualquier cosa".

```mathematica
lista = {{a,a},{b,a},{b,b},{a,b}};
Cases[lista, {a,_}]   (* {{a,a},{a,b}} *)
Cases[lista, {c,_}]   (* {} *)
```

### Operadores
| Lógicos | Relacionales |
|---|---|
| `!` no · `&&` y · `\|\|` o | `==` igual · `=!=` distinto · `>` `<` `>=` `<=` |

`===` / `=!=` comparan **estructura exacta** y devuelven siempre `True`/`False`. Úsalos para comparar listas.

### Programación
```mathematica
If[cond, siVerdad, siFalso]
For[inicio, test, incremento, cuerpo]
While[cond, cuerpo]
Do[cuerpo, {i, 1, n}]
Do[cuerpo, {x, lista}]     (* recorre los elementos de una lista *)
```

### Módulos (funciones)
```mathematica
nombre[param_] := Module[{varsLocales},
   acciones;
   resultado          (* o Return[resultado] *)
]
```

Ejemplo (suma de los `n` primeros enteros):
```mathematica
suma[n_Integer] := Module[{i, suma1},
   suma1 = 0;
   For[i = 1, i <= n, i++, suma1 = suma1 + i];
   Return[suma1];
]
suma[3]   (* 6 *)
```

> 💡 **Truco importante:** `Return[...]` **dentro de un `For`/`While`/`Do`** solo sale del bucle, no del módulo. Para evitar problemas, guarda el resultado en una variable y devuélvelo **al final** (la última expresión del módulo es lo que devuelve).

---

## 2. Práctica 1 — Palabras y lenguajes

### Representación
| Objeto | Representación | Ejemplo |
|---|---|---|
| Palabra | lista de símbolos | `abbaca` → `{a,b,b,a,c,a}` |
| Palabra vacía λ | lista vacía | `{}` |
| Lenguaje finito | lista de palabras (lista de listas) | `{abba, bb}` → `{{a,b,b,a},{b,b}}` |
| Lenguaje vacío ∅ | | `{}` |
| Lenguaje `{λ}` | | `{{}}` |

### Ejercicios (con solución)

**Ej. 1 — Nº de ocurrencias `|x|ₐ`**
```mathematica
ocurrencias[x_List, a_] := Count[x, a]
```

**Ej. 2 — Potencia de una palabra `xⁿ`**
```mathematica
potenciaPalabra[x_List, n_Integer] := Flatten[Table[x, {n}], 1]
```

**Ej. 3 — Prefijos** (incluye `λ` y la propia palabra)
```mathematica
prefijos[x_List] := Table[Take[x, i], {i, 0, Length[x]}]
```

**Ej. 4 — Sufijos**
```mathematica
sufijos[x_List] := Table[Drop[x, i], {i, 0, Length[x]}]
```

**Ej. 5 — Segmentos** (subcadenas consecutivas, incluye `λ`)
```mathematica
segmentos[x_List] := Module[{n = Length[x]},
  DeleteDuplicates[
    Join[{{}}, Flatten[Table[Take[x, {i, j}], {i, 1, n}, {j, i, n}], 1]]]
]
```

**Ej. 6 — Producto de lenguajes `L1·L2`** (todas las concatenaciones `uv`)
```mathematica
producto[L1_List, L2_List] :=
  DeleteDuplicates[Flatten[Table[Join[u, v], {u, L1}, {v, L2}], 1]]
```
Ejemplo: `L1={a,bb,aba}`, `L2={λ,ba,bba}` → `{a, bb, aba, abba, bbba, ababa, bbbba, ababba}`.

**Ej. 7 — Unión**
```mathematica
unionLeng[L1_List, L2_List] := DeleteDuplicates[Join[L1, L2]]
```

**Ej. 8 — Potencia de lenguaje `Lⁿ`** (`L⁰ = {λ}`, y se multiplica `n` veces)
```mathematica
potenciaLeng[L_List, n_Integer] := Module[{r = {{}}, i},
  For[i = 1, i <= n, i++, r = producto[r, L]];
  r
]
```

**Ej. 9 — Nº par de `a` y al menos dos `b`**
```mathematica
ej9[x_List] := EvenQ[Count[x, a]] && Count[x, b] >= 2
```

**Ej. 10 — Nº par de `b` después de la última `c`** (si no hay `c` → `False`)
```mathematica
ej10[x_List] := Module[{pos = Position[x, c]},
  If[pos === {}, False, EvenQ[Count[Drop[x, pos[[-1, 1]]], b]]]
]
```

**Ej. 11 — `s` es subpalabra de `x`** (símbolos en orden, no necesariamente consecutivos). Método voraz: recorrer `x` y avanzar en `s` cada vez que coincide.
```mathematica
subpalabra[x_List, s_List] := Module[{j = 1, i},
  For[i = 1, i <= Length[x] && j <= Length[s], i++,
    If[x[[i]] === s[[j]], j++]
  ];
  j > Length[s]
]
```

**Ej. 12 — Posición del primer segmento `xn` en `xm`** (o `False`)
```mathematica
posicion[xn_List, xm_List] := Module[{n = Length[xn], m = Length[xm], i = 1, res = False},
  While[i <= m - n + 1 && res === False,
    If[Take[xm, {i, i + n - 1}] === xn, res = i];
    i++
  ];
  res
]
```

**Ej. 13 — Posiciones donde aparece una palabra de `M` en `x`** → lista de `{posición inicial, palabra}`
```mathematica
buscarNaive[M_List, x_List] := Module[{r = {}, i, p, n = Length[x]},
  For[i = 1, i <= n, i++,
    Do[
      If[i + Length[p] - 1 <= n && Take[x, {i, i + Length[p] - 1}] === p,
         AppendTo[r, {i, p}]],
      {p, M}]
  ];
  r
]
```
> Coste (método *naive*): `O(n · |p| · |x|)`, con `n` = nº de patrones, `|p|` = longitud del patrón más largo, `|x|` = longitud del texto. Las prácticas 3 y 4 lo mejoran.

---

## 3. Práctica 2 — Autómatas finitos

### Representación
Un AF `A = (Q, Σ, δ, q0, F)` se guarda como una lista de 5 componentes:

```mathematica
A = {est, alf, trans, ini, fin}
```

| Componente | Índice | Contenido |
|---|---|---|
| `est` | `A[[1]]` | lista de estados |
| `alf` | `A[[2]]` | lista de símbolos |
| `trans` | `A[[3]]` | lista de transiciones `{origen, símbolo, destino}` |
| `ini` | `A[[4]]` | estado inicial |
| `fin` | `A[[5]]` | lista de estados finales |

- Una transición **λ** se escribe con el símbolo `{}`: `{2, {}, 3}`.

Ejemplo (AFD):
```mathematica
A = {{1,2,3}, {a,b},
     {{1,a,1},{1,b,2},{2,a,3},{2,b,2},{3,a,3},{3,b,3}},
     1, {1,2}}
```

### Tipos de autómata
| Tipo | Características |
|---|---|
| **AFD** | Una sola transición por (estado, símbolo); sin λ |
| **AFN** | Puede haber varias transiciones por (estado, símbolo) |
| **AFN-λ** | Además admite transiciones λ |

- **AFD completo** (completamente especificado): para **todo** estado y **todo** símbolo hay transición.
- **Bideterminista**: un único final y no hay dos transiciones con el mismo símbolo que lleguen al mismo estado.

### Ejercicios (con solución)

**Ej. 1 — ¿Es determinista?** (sin λ y sin dos transiciones con igual par origen-símbolo)
```mathematica
determinista[A_List] := Module[{t = A[[3]], pares},
  pares = Map[{#[[1]], #[[2]]} &, t];
  Cases[t, {_, {}, _}] === {} && Length[pares] == Length[DeleteDuplicates[pares]]
]
```

**Ej. 2 — ¿Es bideterminista?** (un único final y pares símbolo-destino sin repetir)
```mathematica
bideterminista[A_List] := Module[{t = A[[3]], pares},
  pares = Map[{#[[2]], #[[3]]} &, t];
  Length[A[[5]]] == 1 && Length[pares] == Length[DeleteDuplicates[pares]]
]
```

**Ej. 3 — ¿AFD completo?** (siendo AFD: nº de transiciones = |Q|·|Σ|)
```mathematica
completo[A_List] := Length[A[[3]]] == Length[A[[1]]] * Length[A[[2]]]
```

**Ej. 4 — Análisis de una palabra en un AFD**
```mathematica
aceptaAFD[A_List, x_List] := Module[{q = A[[4]], i, c, ok = True},
  For[i = 1, i <= Length[x] && ok, i++,
    c = Select[A[[3]], #[[1]] === q && #[[2]] === x[[i]] &];
    If[c === {}, ok = False, q = c[[1, 3]]]
  ];
  ok && MemberQ[A[[5]], q]
]
```

**Ej. 5 — `x ∈ L(A1) ∪ L(A2)`**
```mathematica
perteneceUnion[A1_List, A2_List, x_List] := aceptaAFD[A1, x] || aceptaAFD[A2, x]
```

**Ej. 6 — `x ∈ L(A1) ∩ L(A2)`**
```mathematica
perteneceInterseccion[A1_List, A2_List, x_List] := aceptaAFD[A1, x] && aceptaAFD[A2, x]
```

**Ej. 7 — `δ(C, a)` en un AFN** (estados alcanzables desde cualquier estado de `C` con `a`)
```mathematica
delta[A_List, C_List, a_] :=
  Union[Map[#[[3]] &, Select[A[[3]], MemberQ[C, #[[1]]] && #[[2]] === a &]]]
```
Ejemplo: con el AFN del enunciado, `delta[A, {1,3}, a]` → `{1,2}`.

**Ej. 8 — Análisis en un AFN** (conjunto de estados activos; acepta si alguno es final)
```mathematica
aceptaAFN[A_List, x_List] := Module[{C = {A[[4]]}, i},
  For[i = 1, i <= Length[x], i++, C = delta[A, C, x[[i]]]];
  Intersection[C, A[[5]]] =!= {}
]
```

**Ej. 9 — λ-clausura de un estado** (estados alcanzables solo con transiciones λ, incluido él mismo)
```mathematica
clausuraLambda[A_List, q_] := Module[{C = {q}, nuevo = {q}, sig},
  While[nuevo =!= {},
    sig = Complement[
      Union[Map[#[[3]] &, Select[A[[3]], MemberQ[nuevo, #[[1]]] && #[[2]] === {} &]]],
      C];
    C = Union[C, sig];
    nuevo = sig
  ];
  C
]
```

**Ej. 10 — Propiedad P** (cada símbolo lleva siempre a **un único** estado destino)
```mathematica
propiedadP[A_List] := And @@ Table[
  Length[Union[Map[#[[3]] &, Select[A[[3]], #[[2]] === s &]]]] <= 1,
  {s, A[[2]]}]
```

**Funciones auxiliares para los ej. 11 y 12** — destino de `q` tras leer `u` en un AFD completo (`δ*(q,u)`):
```mathematica
destino[A_List, q_, u_List] :=
  Fold[Function[{e, s}, Select[A[[3]], #[[1]] === e && #[[2]] === s &][[1, 3]]], q, u]
```

**Ej. 11 — `u` representa el autómata** (la aplicación `q ↦ δ(q,u)` es una **permutación** de los estados: todos se alcanzan)
```mathematica
representa[A_List, u_List] :=
  Sort[Map[destino[A, #, u] &, A[[1]]]] === Sort[A[[1]]]
```

**Ej. 12 — `u` sincroniza el autómata** (desde **todos** los estados se llega al **mismo** estado)
```mathematica
sincroniza[A_List, u_List] :=
  Length[Union[Map[destino[A, #, u] &, A[[1]]]]] == 1
```

---

## 4. Práctica 3 — Árbol aceptor de prefijos y AFN

### Problema: *String / Pattern Matching*
Encontrar en qué posiciones de un texto `x` aparece algún patrón de un conjunto `M`. Útil en biología molecular, genética, compiladores, etc.

### Árbol aceptor de prefijos `AAP(M)`
AFD que acepta **exactamente** `M`. Definición formal:

| Elemento | Definición |
|---|---|
| `Q` | `Pref(M)` (todos los prefijos de las palabras de `M`) |
| `q0` | `λ` |
| `F` | `M` |
| `δ(x, a)` | `xa` si `xa ∈ Q`; **indefinida** en caso contrario |

💡 Cada estado se identifica con el prefijo que representa. Es un árbol: se sigue cada palabra símbolo a símbolo.

### AFN para `Σ*M`
Se parte del `AAP(M)` y se **añade un bucle en el estado inicial con todos los símbolos del alfabeto**. Así se acepta cualquier texto que **termine** en una palabra de `M`.

### Análisis no determinista modificado
Se analiza el texto símbolo a símbolo manteniendo el **conjunto de estados activos**. Cada vez que entre los activos hay un estado final, se ha detectado un patrón (el propio estado final es el patrón).

Ejemplo: `x = bbaaabab b`, `M` como en el enunciado
- tras `bb` se activa `{b,b}` (final) → patrón `bb`
- tras `bbaaa` se activan `{a}` y `{a,a,a}` (finales) → patrones `a` y `aaa`

> Se detecta el patrón al **terminar** de leerlo, en la posición `i`. La posición que se devuelve es la **inicial**: `i − |p| + 1`.

### Ejercicios (con solución)

**Ej. 1 — Árbol aceptor de prefijos** (usa `prefijos` de la práctica 1)
```mathematica
aap[M_List] := Module[{est, alf, trans},
  est = DeleteDuplicates[Flatten[Map[prefijos, M], 1]];
  alf = Union[Flatten[M]];
  trans = Map[{Drop[#, -1], Last[#], #} &, Select[est, # =!= {} &]];
  {est, alf, trans, {}, DeleteDuplicates[M]}
]
```

**Ej. 2 — AFN que acepta `Σ*M`** (añadir bucles en el inicial)
```mathematica
afnSigmaM[M_List] := Module[{A = aap[M]},
  {A[[1]], A[[2]],
   Join[A[[3]], Map[{A[[4]], #, A[[4]]} &, A[[2]]]],
   A[[4]], A[[5]]}
]
```

**Ej. 3 — Búsqueda eficiente con el AFN** (usa `delta` de la práctica 2)
```mathematica
buscarAFN[M_List, x_List] := Module[{A = afnSigmaM[M], C, i, f, p, r = {}},
  C = {A[[4]]};
  For[i = 1, i <= Length[x], i++,
    C = delta[A, C, x[[i]]];
    f = Intersection[C, A[[5]]];
    Do[AppendTo[r, {i - Length[p] + 1, p}], {p, f}]
  ];
  r
]
```
Resultado: lista de `{posición inicial, patrón}`. El orden puede diferir del enunciado; para ordenar: `Sort[buscarAFN[M, x]]`.

---

## 5. Práctica 4 — Autómata diccionario

### Idea
Es la versión **determinista** de la búsqueda: un único estado activo en cada momento, así que cada símbolo del texto se procesa en un solo paso (mejor coste temporal que el AFN).

### Definición de `AD_M = (Q, Σ, δ, q0, F)`

| Elemento | Definición |
|---|---|
| `Q` | `Pref(M)` |
| `q0` | `λ` |
| `F` | `Pref(M) ∩ Σ*M` → estados cuya palabra tiene **algún sufijo en `M`** |
| `δ(x, a)` | `h(xa)`, donde `h(u)` = **sufijo más largo de `u` que está en `Pref(M)`** |

### Diferencias con el AAP(M)
1. **Finales:** además de `M`, son finales los prefijos que tienen un sufijo en `M` (ej.: `aa` es final porque su sufijo `a ∈ M`).
2. **Transiciones:** el AD es **completo**; las transiciones que no existían en el AAP se calculan con `h`.

Ejemplo: `δ({a,b}, a) = h(aba) = a`, porque el sufijo más largo de `aba` que es prefijo de algún patrón es `a`.

### Patrones asociados a cada estado final
En cada estado final `u` se anotan **todos los patrones que son sufijo de `u`**. Ejemplo con `M = {a, bb, aaa, aab, abb, aaab, aaba, aabab, aabbb}`:

| Estado | Patrones |
|---|---|
| `a` | a |
| `aa` | a |
| `bb` | bb |
| `aaa` | a, aaa |
| `aab` | aab |
| `abb` | bb, abb |
| `aaab` | aab, aaab |
| `aaba` | a, aaba |
| `aabb` | bb, abb |
| `aabab` | aabab |
| `aabbb` | bb, aabbb |

### Análisis determinista
Se parte de `λ`, se lee cada símbolo moviéndose por `δ`, y **cada vez que se llega a un estado final** se informa de los patrones asociados.

Ejemplo `x = bbaaababb`: `λ →b b →b bb(final: bb) →a a(final: a) → aa → aaa → aaab → aaba → aabab → abb`.

### Ejercicios (con solución)

**Ej. 1 — Sufijo más largo de `u` que pertenece a `M`** (se prueban sufijos de mayor a menor longitud; devuelve `Null` si no hay ninguno)
```mathematica
sufijoMasLargo[u_List, M_List] := Module[{i = 0, res = Null},
  While[res === Null && i <= Length[u],
    If[MemberQ[M, Drop[u, i]], res = Drop[u, i]];
    i++
  ];
  res
]
```

**Ej. 2 — Autómata diccionario**
```mathematica
diccionario[M_List] := Module[{est, alf, trans, fin},
  est = DeleteDuplicates[Flatten[Map[prefijos, M], 1]];
  alf = Union[Flatten[M]];
  trans = Flatten[
    Table[{q, a, sufijoMasLargo[Append[q, a], est]}, {q, est}, {a, alf}], 1];
  fin = Select[est, sufijoMasLargo[#, M] =!= Null &];
  {est, alf, trans, {}, fin}
]
```
- `h(xa)` se calcula con `sufijoMasLargo[Append[q,a], est]` (el sufijo más largo **que es prefijo**, es decir, que está en `est`).
- Estado final ⇔ `sufijoMasLargo[estado, M]` no es `Null` (tiene un sufijo en `M`).

**Ej. 3 — Búsqueda con el autómata diccionario** (devuelve `{posición inicial, patrón}`)
```mathematica
buscarAD[AD_List, M_List, x_List] := Module[{q = AD[[4]], i, p, r = {}},
  For[i = 1, i <= Length[x], i++,
    q = Select[AD[[3]], #[[1]] === q && #[[2]] === x[[i]] &][[1, 3]];
    If[MemberQ[AD[[5]], q],
      Do[If[Length[p] <= Length[q] && Take[q, -Length[p]] === p,
            AppendTo[r, {i - Length[p] + 1, p}]],
         {p, M}]
    ]
  ];
  r
]
```
> Si solo se piden las **posiciones**, basta con anotar `i` cada vez que `q` sea final (posición donde **termina** una ocurrencia).

---

## 6. Resumen y errores típicos

### Comparativa de métodos de búsqueda

| Método | Autómata | Análisis | Idea clave |
|---|---|---|---|
| Naive (P1) | — | Probar cada patrón en cada posición | `O(n·|p|·|x|)` |
| AFN (P3) | `AAP(M)` + bucle inicial (`Σ*M`) | Conjunto de estados activos | Final activo ⇒ patrón detectado |
| Diccionario (P4) | `AD_M` (AFD completo) | Un único estado | `δ(x,a) = h(xa)`; recorre el texto **una sola vez** |

### Fórmulas de un vistazo
- `AAP(M)`: `Q = Pref(M)`, `q0 = λ`, `F = M`, `δ(x,a) = xa` si `xa ∈ Q`.
- `AFN Σ*M`: `AAP(M)` + `{λ, a, λ}` para todo `a ∈ Σ`.
- `AD_M`: `F = Pref(M) ∩ Σ*M`, `δ(x,a) = h(xa)`.

### ⚠️ Errores típicos en Mathematica
- Olvidar que `Append`, `Join`, `Sort`... **no modifican** la lista.
- Usar `Return` **dentro de un bucle** esperando salir del módulo (solo sale del bucle).
- Comparar listas con `==` en vez de `===`.
- `Union` **ordena**; si quieres conservar el orden, usa `DeleteDuplicates`.
- Confundir `{}` como **palabra vacía** y `{{}}` como **lenguaje que contiene la palabra vacía**.
- Los índices empiezan en **1**, no en 0.
- Posición de un patrón detectado: `i − |p| + 1` (posición **inicial**), no `i`.

