- [Aula 01 - Apresentação](#aula-01---apresenta%c3%a7%c3%a3o)
- [Aula 02 - Kotlin](#aula-02---kotlin)
- [Aula 03 - Implementação de um avaliador de expressões em Kotlin](#aula-03---implementa%c3%a7%c3%a3o-de-um-avaliador-de-express%c3%b5es-em-kotlin)
- [Aula 04 - Laboratório](#aula-04---laborat%c3%b3rio)

---

# Aula 01 - Apresentação

_11-09-2019 (20:00/23h00 - G.0.08)_

- Apresentação
- Âmbito da disciplina
- Avaliação teórica e prática (3 entregas)

---

# Aula 02 - Kotlin

_13-09-2019 (18:30/20h00 - G.2.07)_

- Introdução ao ambiente de programação em Kotlin
- [Compilador Kotlin de linha de comando (`kotlinc`)](https://kotlinlang.org/docs/tutorials/command-line.html)
- Modelo de execução sobre a JVM
- Exercícios: [Kotlin Koans](https://play.kotlinlang.org/koans/)

- Caracterização geral da linguagem Kotlin:
  - Tipificação estática com inferência de tipos
  - _Object-Oriented_ com suporte para os estilos imperativo e funcional
- Funções: `fun [<parametros de tipo>] <nome> ([parametros formais]) : [tipo retorno] {...}`
- Tipo Função -- notação especial correspondente à assinatura, i.e. `(Tipo de Parametros)` `->` `Tipo Retorno`
- Tipo Função e.g. `(Int) -> String`, `() -> Unit`, entre outros.
- _Typealias_ e.g. `Predicate<T> = (T) -> Boolean`
- **lambdas**: `{ param1, param2, ... -> block }` or `{ block }`
- `it` -- _implicit lambda parameter_
- _Function references_ - `::` like Java
- SAM (_Single Abstract Method_) compatível com lambda
- _read-only_ (e.g. `listOf()`, `setOf`) `<vs>` _mutable collections_ (e.g. `mutableListOf`, `mutableSetOf`)

---

- `?` for _Nullable_ -- `val variable: Type? = value`
- `?.` -- _safe call_ -- access member only if not `null`. Otherwise returns null.

---

**Recursos**

- [Código da aula](https://github.com/isel-leic-pdm/PDM-1920-LI51N/commit/2ddb8588eaa3a5cbf5627ff786719669ce472541)

- [TPC 01](TPC#tpc-01)

# Aula 03 - Implementação de um avaliador de expressões em Kotlin

_18-09-2019 (20:00/23h00 - G.0.08)_

- Implementação um avaliador de expressões aritméticas em notação prefixa.
  - **Não** são contempladas prioridades entre operadores. A prioridade é dada pela ordem de processamento das operações.
  - As expressões podem ser **constantes** (e.g. `73`, `9`, etc) ou **binárias** (e.g. `+ 2 3`, `* 5 12`, etc) ou **compostas** pelas expressões anteriores.

  - Exemplos:
    - A avaliação da expressão `* + 3 4 + 7 2` tem o resultado 63 e é equivalente ao resultado de `(3 + 4) * (7 + 2)`.
    - A expressão `* + 3 4 + 7 2 5` tem o mesmo resultado que o anterior porque o 5 é ignorado, já que a última expressão binária fica completa em `+ 7 2`.
    - No caso  de `+ 3 4 * + 7 2 5` tem o resultado 7 porque a avaliação termina com apenas `+ 3 4`. 
    - A expressão `* 3 4 + 4` dá 12. A avaliação termina com `* 3 4`. Se por outro lado tivéssemos. `+ * 3 4 4` daria 16 `<=>` `(3 x 4) + 4`.

**Recursos**

- [Código da aula](https://github.com/isel-leic-pdm/PDM-1920-LI51N/commit/24bfd7d6a4d3b920bbea0a8d2496cb9e416616e4)

---

# Aula 04 - Laboratório

_20-09-2019 (18:30/20h00 - G.2.07)_

Aula de laboratório. Resolução dos [Kotlin Koans](https://play.kotlinlang.org/koans/)

---

