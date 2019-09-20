- [Aula 01 - Apresentação](#aula-01---apresenta%c3%a7%c3%a3o)
- [Aula 02 - Kotlin](#aula-02---kotlin)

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
