# Ejercicios de Flex y Bison

Este repositorio contiene una serie de ejercicios prácticos para aprender el uso de **Flex** (generador de analizadores léxicos) y **Bison** (generador de analizadores sintácticos), progresando desde un contador simple de caracteres hasta una calculadora completa con precedencia de operadores.

## Requisitos

- `flex`
- `bison`
- `gcc`

Instalación en distribuciones basadas en Debian/Ubuntu:

```bash
sudo apt install flex bison gcc
```

---

## Ejemplo 1 — Contador de líneas, palabras y caracteres

**Archivo:** `Ejemplo1.l`

Analizador léxico básico que cuenta cuántas líneas, palabras y caracteres tiene el texto de entrada, de forma similar al comando `wc`. Reconoce tres tipos de patrones:

- `[a-zA-Z]+`: una secuencia de letras se cuenta como una palabra, y se suman sus caracteres.
- `\n`: un salto de línea incrementa el contador de líneas y de caracteres.
- `.`: cualquier otro carácter simplemente se cuenta.

Al finalizar la entrada (con `Ctrl+D`), el programa imprime los tres contadores.

### Compilación y ejecución

```bash
flex Ejemplo1.l
cc lex.yy.c -o a.out -lfl
./a.out
```

### Captura de ejecución

![Ejecución Ejemplo 1](capturas/ejemplo1.png)

En la captura se ingresó la frase *"The boys stood on the burning deck shelling peanuts by the peck"*, obteniendo como resultado `2 12 65` (2 líneas, 12 palabras, 65 caracteres).

---

## Ejemplo 2 — Traductor inglés británico a inglés americano

**Archivo:** `Ejemplo2.l`

Este ejercicio muestra cómo usar Flex para hacer sustituciones de texto. Reconoce palabras específicas en inglés británico y las reemplaza por su equivalente en inglés americano:

| Entrada        | Salida     |
|----------------|------------|
| colour         | color      |
| flavour        | flavor     |
| clever         | smart      |
| smart          | elegant    |
| conservative   | liberal    |

Cualquier otro texto (`.`) se imprime tal cual, sin modificaciones.

### Compilación y ejecución

```bash
flex Ejemplo2.l
cc lex.yy.c -o a.out -lfl
./a.out
```

### Captura de ejecución

![Ejecución Ejemplo 2](capturas/ejemplo2.png)

Se puede observar cómo cada palabra ingresada (`colour`, `flavour`, `clever`, `smart`, `elegant`, `conservative`) es reemplazada por su equivalente correspondiente.

---

## Ejemplo 3 — Reconocimiento de tokens de una calculadora

**Archivo:** `Ejemplo3.l`

Primer paso hacia la construcción de una calculadora: en lugar de evaluar expresiones, este analizador se limita a **reconocer e imprimir el nombre de cada token** que compone la expresión matemática:

- Operadores `+`, `-`, `*`, `/`, `|` (valor absoluto) → `PLUS`, `MINUS`, `TIMES`, `DIVIDE`, `ABS`.
- Números (`[0-9]+`) → `NUMBER <valor>`.
- Saltos de línea → `NEWLINE`.
- Espacios y tabulaciones se ignoran.
- Cualquier otro carácter se reporta como `Mystery character`.

### Compilación y ejecución

```bash
flex Ejemplo3.l
cc lex.yy.c -o a.out -lfl
./a.out
```

### Captura de ejecución

![Ejecución Ejemplo 3](capturas/ejemplo3.png)

Con la entrada `12+34` se obtienen los tokens `NUMBER 12`, `PLUS`, `NUMBER 34` y `NEWLINE`. Con `5 6 / 7q` se observa además cómo el carácter `q`, al no ser reconocido, se reporta como `Mystery character q`.

---

## Ejemplo 4 — Tokens con códigos numéricos (previo a Bison)

**Archivo:** `Ejemplo4.l`

Evolución del ejemplo anterior: en vez de imprimir el nombre del token como texto, se definen los tokens como constantes numéricas mediante un `enum` (`NUMBER = 258`, `ADD = 259`, `SUB = 260`, `MUL = 261`, `DIV = 262`, `ABS = 263`, `EOL = 264`), tal como los manejaría internamente un parser generado por Bison. El valor de los números se guarda en la variable global `yylval`.

La función `main` llama repetidamente a `yylex()` e imprime el código numérico de cada token; si el token es un `NUMBER`, también imprime su valor.

### Compilación y ejecución

```bash
flex Ejemplo4.l
cc lex.yy.c -o a.out -lfl
./a.out
```

### Captura de ejecución

![Ejecución Ejemplo 4](capturas/ejemplo4.png)

Con la entrada `12+34` se obtienen los códigos `258 = 12`, `259`, `258 = 34` y `264` (fin de línea). Con `/ 34 + |45` se ven los códigos `262`, `258 = 34`, `259`, `263`, `258 = 45` y `264`.

---

## Ejemplo 5 — Calculadora completa con Flex + Bison

**Archivos:** `Ejemplo5.l`, `Ejemplo5.y` (y los generados `Ejemplo5.tab.c`, `Ejemplo5.tab.h`, `lex.yy.c`)

Este es el ejercicio final, donde se integran **Flex** y **Bison** para construir una calculadora funcional capaz de evaluar expresiones con precedencia de operadores (`*` y `/` antes que `+` y `-`) y valor absoluto (`|`).

- `Ejemplo5.y` (gramática de Bison) define las reglas sintácticas: `calclist`, `exp`, `factor` y `term`, respetando la precedencia habitual de las operaciones aritméticas, y calcula el resultado de cada línea de entrada, imprimiéndolo con `= resultado`.
- `Ejemplo5.l` (analizador de Flex) ahora incluye el encabezado `Ejemplo5.tab.h` (generado por Bison) en lugar de definir los tokens manualmente, para que ambos programas compartan la misma definición de tokens.

### Proceso de compilación

A diferencia de los ejemplos anteriores, aquí se generan primero los archivos del parser con `bison`, luego el analizador léxico con `flex`, y finalmente se compila y enlaza todo junto:

```bash
bison -d Ejemplo5.y      # genera Ejemplo5.tab.c y Ejemplo5.tab.h
flex Ejemplo5.l           # genera lex.yy.c
gcc -o calculadora Ejemplo5.tab.c lex.yy.c -lfl
./calculadora
```

### Captura 1: error por archivo Flex faltante

![Error al compilar Ejemplo 5](capturas/ejemplo5_error.png)

En esta primera captura se ejecuta `gcc Ejemplo5.tab.c -o calculadora` **sin haber generado antes `lex.yy.c` con `flex`**. Al faltar la implementación de `yylex()` y `yyerror()` (que en este flujo de trabajo se espera que provengan del analizador léxico), el compilador arroja los errores:

```
Ejemplo5.tab.c: In function ‘yyparse’:
Ejemplo5.tab.c:981:16: error: implicit declaration of function ‘yylex’
Ejemplo5.tab.c:1152:7: error: implicit declaration of function ‘yyerror’; did you mean ‘yyerrok’?
```

Esto ocurre porque el paso `flex Ejemplo5.l` (que genera `lex.yy.c` con la definición de `yylex`) fue omitido antes de compilar.

### Captura 2: compilación y ejecución correctas

![Ejecución correcta Ejemplo 5](capturas/ejemplo5_ok.png)

En esta segunda captura se sigue el orden completo y correcto: primero `bison -d Ejemplo5.y`, luego `flex Ejemplo5.l`, y finalmente `gcc -o calculadora Ejemplo5.tab.c lex.yy.c -lfl`. Con la calculadora ya funcionando, se prueban varias expresiones:

| Expresión  | Resultado |
|------------|-----------|
| `2+3`      | `= 5`     |
| `10-3`     | `= 7`     |
| `4+2*2`    | `= 8`     |
| `15/3-3`   | `= 2`     |

Los resultados confirman que la calculadora respeta correctamente la precedencia de operadores (por ejemplo, `4+2*2 = 8` y no `12`, ya que la multiplicación se resuelve antes que la suma).

---

## Resumen del flujo de aprendizaje

| Ejercicio | Concepto clave |
|-----------|-----------------|
| 1 | Uso básico de reglas y expresiones regulares en Flex |
| 2 | Sustitución de texto y coincidencia de literales |
| 3 | Tokenización con impresión de nombres de token |
| 4 | Tokenización con códigos numéricos (`enum`), preparación para Bison |
| 5 | Integración completa de Flex + Bison: análisis léxico + sintáctico + evaluación |
