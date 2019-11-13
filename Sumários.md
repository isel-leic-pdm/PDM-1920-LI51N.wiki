- [Aula 01 - Apresentação](#aula-01---apresenta%c3%a7%c3%a3o)
- [Aula 02 - Kotlin](#aula-02---kotlin)
- [Aula 03 - Implementação de um avaliador de expressões em Kotlin](#aula-03---implementa%c3%a7%c3%a3o-de-um-avaliador-de-express%c3%b5es-em-kotlin)
- [Aula 04 - Laboratório](#aula-04---laborat%c3%b3rio)
- [Aula 05 - Android Intro](#aula-05---android-intro)
- [Aula 06 - Ciclo de vida de uma Activity. Suporte para internacionalização](#aula-06---ciclo-de-vida-de-uma-activity-suporte-para-internacionaliza%c3%a7%c3%a3o)
- [Aula 07 - _Lifecycle-Aware Components_. *Custom Views*. *Explicit Intens*](#aula-07---lifecycle-aware-components-custom-views-explicit-intens)
- [Aula 08 - `onSaveInstanceState` e `Serializable` e `Parcelable`](#aula-08---onsaveinstancestate-e-serializable-e-parcelable)
- [Aula 09 - Não houve aula](#aula-09---n%c3%a3o-houve-aula)
- [Aula 10 - View Model](#aula-10---view-model)
- [Aula 11 - ViewModel (continuação). RecyclerView e biblioteca Volley](#aula-11---viewmodel-continua%c3%a7%c3%a3o-recyclerview-e-biblioteca-volley)
- [Aula 12 - *Refactoring* dos projeto RecyclerView e Http](#aula-12---refactoring-dos-projeto-recyclerview-e-http)
- [Aula 13 - Aula prática](#aula-13---aula-pr%c3%a1tica)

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

---

**Recursos**

- [Código da aula](https://github.com/isel-leic-pdm/PDM-1920-LI51N/commit/24bfd7d6a4d3b920bbea0a8d2496cb9e416616e4)

---

# Aula 04 - Laboratório

_20-09-2019 (18:30/20h00 - G.2.07)_

Aula de laboratório. Resolução dos [Kotlin Koans](https://play.kotlinlang.org/koans/)

---

# Aula 05 - Android Intro

_25-09-2019 (20:00/23h00 - G.0.08)_

- _Basic parts_: Manifest, Main Activity e Gradle build
- `Activity`:
  - **visual** + **comportamento**
  - _UI Component_ (subclasse de `Context`)
  - Visual (`src/main/res/layout/...xml`) + comportamento (`src/main/java`)
  - Analogia ao _front-end_ Web: visual (HTML e CSS) + comportamento (Javascript)
  - Ciclo de vida, i.e. `Created`, `Started` (visível), `Resumed` (primeiro plano), `Paused`, `Stopped`, etc
  - Métodos "gancho", i.e. `onCreated()`, `onStarted()`, etc

  - São iniciadas por instâncias de `Intent`
- `Intent`:
  - mensagem assíncrona;
  - ligação entre componentes (e.g. _Activities_)
  - _Main Activity_ `<--` `intent.action.MAIN`
- UI = _Layouts_ + _Widgets_:
  - _Layouts_ = `ViewGroup` objects = _widget containers_
  - _Widgets_ = `View objects` = UI components e.g. botões, caixas de texto, etc
- `ConstraintLayout`
- _Android Studio Layout Editor_ `--->` `activity_...xml`
- `R` - classe gerada dinamicamente com constantes dos identificadores (e.g. `R.id.buttonSend`)
- Eventos e _Listeners_ -- `view.setOnClickListener(View -> Unit)`
- `findViewById(@IdRes int id)`
  - Em kotlin esta chamada não é necessária uma vez que existem propriedades de extensão como o mesmo nome do id de cada View do layout da Activity

---

**Recursos**
  
- [Código da aula](https://github.com/isel-leic-pdm/PDM-1920-LI51N/commit/cf6f7ad3f3bf962b4fb173686a885d8fc6a1f15f)
- [Build your first App in Android](https://developer.android.com/training/basics/firstapp)

---

# Aula 06 - Ciclo de vida de uma Activity. Suporte para internacionalização

_27-09-2019 (18:30/20h00 - G.2.07)_

- `Activity`: ciclo de vida
  - _demo_: _logging lifecycle state transitions_ e.g. `override fun onStart(){...}`

- Suporte para internacionalização em aplicações Android. 

---

**Recursos**
  
- [Código da aula]()
- [Understand the Activity Lifecycle](https://developer.android.com/guide/components/activities/activity-lifecycle)
- [Support different languages and cultures](https://developer.android.com/training/basics/supporting-devices/languages)
  
---

# Aula 07 - _Lifecycle-Aware Components_. *Custom Views*. *Explicit Intens*

_02-10-2019 (20:00/23h00 - G.0.08)_

- Intercalação entre estados de _activities_ da mesma App.
- _Lifecycle-Aware Components_ : 
  - `LifecycleOwner` `---->` `LifecycleObserver`
  - `myLifecycleOwner.getLifecycle().addObserver(MyObserver())`
  - e.g. `@OnLifecycleEvent(Lifecycle.Event.ON_START)`

---

- `Intent` - representa uma mensagem assíncrona; ligação entre componentes (e.g. _Activities_)
   - e.g. `Intent(this, DisplayMessageActivity::class.java)`:
   - _Exlicit_: identifica o tipo da actividade a ser instanciada (`DisplayMessageActivity::class.java`)
   - `putExtra(key, value)` e `getStringExtra(key)`
- Iniciação de outra activity através de um Intent explícito `startActivity(intent)`
- _Android Manifest_: `android:parentActivityName` `-->` navegação

---

- _Custom Views_:
  - `constructor(context: Context, attrs: AttributeSet)`
  - _custom drawing_: `onDraw(canvas: Canvas)` e `Paint`
  - _interaction_: `override fun onTouchEvent(event: MotionEvent)`
- Concepção da app `Scrible`:
  - `ScribleView` `--->*` `Line`  `--->*` `XyPair`
- Implementação de `ScribleView`:

```kotlin
val lines : MutableList<Line> = mutableListOf()
var curr : Line? = null

override fun onDraw(canvas: Canvas) = lines.forEach { it.draw(canvas) }
override fun onTouchEvent(event: MotionEvent): Boolean { ... }
```

---

**Recursos**
  
- [Código da aula](https://github.com/isel-leic-pdm/PDM-1920-LI51N/commit/609c49e841538f348edd4e41a8fccd618e71602f)
- [Handling Lifecycles with Lifecycle-Aware Components](https://developer.android.com/topic/libraries/architecture/lifecycle.html)
  
---

# Aula 08 - `onSaveInstanceState` e `Serializable` e `Parcelable`

_04-09-2019 (18:30/20h00 - G.2.07)_

- `Activity` -- `onSaveInstanceState(Bundle)` e `onRestoreInstanceState(Bundle)`
- `Bundle`:
  - Pares chave--valor
  - `put<Primitive>` ou `put<Primitive>Array`
  - Instâncias de tipos complexos `=>` `Serializable` !!! Atenção aos custos !!!
    - Alternativa `Parcelable`
- Implementar `Serializable` em `Line` e `XyPair`
- `View` -- `onSaveInstanceState(): Parcelable` e `onRestoreInstanceState(state: Parcelable)`
- Implementar `Parcelable` em `Line` e `XyPair`: 
  - `writeToParcel(dest: Parcel) : T`
  - `Parcelable.Creator<T>` `::` `createFromParcel(source: Parcel) : T`
  - `Parcelable.Creator<T>` `::` `newArray(int size) : Array<T>`

---

**Recursos**
  
- [Código da aula](https://github.com/isel-leic-pdm/PDM-1920-LI51N/commit/2a495992c657500ec33bb5413ee9de8708e0291d)
- [Parcelable](https://developer.android.com/reference/android/os/Parcelable)
  
---

# Aula 09 - Não houve aula

_09-10-2019 (20:00/23h00 - G.0.08)_

Não houve aula por impossibilidade do docente.

---

# Aula 10 - View Model

_11-10-2019 (18:30/20h00 - G.2.07)_

- *View Model*
  - Manutenção de estado da User Interface (UI), tendo em consideração o cíclo de vida de um controlador de UI, tais como Activities ou Fragments.
  - A instância de ViewModel mantém-se ativa até o [Lifecycle](https://developer.android.com/reference/androidx/lifecycle/Lifecycle.html) a que está associado cessar permanentemente.
  - Implementação de um ViewModel:
  
  ```kotlin
    class MainActivityViewModel : ViewModel() {
    }
  ```
  
  - Obtenção de uma instância de ViewModel: `ViewModelProviders.of(this)[MainActivityViewModel::class`

- Exº Manutenção do estado de uma activity que contém um contador através de ViewModel

---

**Recursos**
  
- [Código da aula](https://github.com/isel-leic-pdm/PDM-1920-LI51N/commit/a61cf0c400f2a1110a512527b64fbe74fc191919)
- [View Model](https://developer.android.com/topic/libraries/architecture/viewmodel) 

---

# Aula 11 - ViewModel (continuação). RecyclerView e biblioteca Volley

_16-10-2019 (20:00/23h00 - G.0.08)_

- Manutenção de estado da aplicação Scrible através de ViewModel.

---

- `RecyclerView` --  1. _scrolling list_, 2. _large data sets_, 3. _data that frequently changes_
- Dependência _gradle_: `'androidx.recyclerview:recyclerview:1.0.0'`
- `RecyclerView`:
  - _view holder object_:
    - Um objeto por cada elemento visualizado
    - Instância de `RecyclerView.ViewHolder`
    - São instanciados apenas o número de _view holders_ necessários à UI
  - _view holder objects_ -- geridos por _adapters_ -- instâncias de `RecyclerView.Adapter`.
  - _adapter_ -- liga (_binds_) _view holders_ aos seus dados `--->` `onBindViewHolder()`
- Implementação de `RecyclerView.Adapter`:
  - `class <Name> : RecyclerView.Adapter<ViewHolder_Name>()`
  - `override fun getItemCount()` -- número de elementos na fonte de dados
  - `override fun onBindViewHolder(holder ...)` -- atribui dados ao `holder`
  - `override fun onCreateViewHolder(parent ... )`:
    1. Obtém a `View` correspondente a um _layout_
    2. _Inflate parent_ com a `View` do ponto 1.
    3. Instância e retorna um novo `ViewHolder`

---

- Implementação da App _GeniuZ_ para apresentação de informações da Last.fm Web API.
- Utilização de `RecyclerView` com implementação de `ArtistAdapter` para dados só em memória (i.e. `Array<ArtistDto>`)
- `LayoutManager` e `LinearLayoutManager`

---

- Android HTTP framework envolve várias ações:
  1. Construção de um pedido HTTP
  2. Execução
  3. Obtenção da resposta
  4. _Parsing_ _headers_ e _body_ e.g. JSON `=>` Objeto
  5. Atualizar a UI.

- _Volley_ - biblioteca HTTP para Android:
  - `'com.android.volley:volley:1.1.1'`
  - `RequestQueue` `---->*` `Request` 
  - Gestão de _worker threads_
  - Entrega a resposta de volta à _main thread_ ( `=>` actualização _safe_ da UI)
  - `Volley.newRequestQueue(context)`
  - `queue.add(request)`
  - `StringRequest(Request.Method,<url>,Response.Listener<String>,Response.ErrorListener)`
  - `AndroidManifest.xml`: `<uses-permission android:name="android.permission.INTERNET" />`
  - Implementação de `LastfmWebApi` via _Volley_ com API baseada em _callbacks_

- Problema: operações de IO, _parsing_ ou qq trabalho de _background_ não pode ocupar a _UI thread_
  
---

**Recursos**
  
- [Código da aula]
  - [Commit 1 - Scrible com ViewModel](https://github.com/isel-leic-pdm/PDM-1920-LI51N/commit/576eb7e982f025a529885ba5b0f063f7fde98e0e)
  - [Commit 2 - Recycler View](https://github.com/isel-leic-pdm/PDM-1920-LI51N/commit/be74fdae7c5c65aacebd1da3f46fecd2fe43afa0)
  - [Commit 3 - Volley](https://github.com/isel-leic-pdm/PDM-1920-LI51N/commit/a0e8cbac2a6e8df14216880f69ceba5dc3d9a7b4)
- [RecyclerView](https://developer.android.com/guide/topics/ui/layout/recyclerview) 
- [Biblioteca Voley](https://developer.android.com/training/volley)

---

# Aula 12 - *Refactoring* dos projeto RecyclerView e Http

_18-10-2019 (18:30/20h00 - G.2.07)_

- Projeto RecyclerView *refactored*
  - Create the interface `LastfmWebApi`
  - Have a blocking (`LastfmWebApiBlocking`) and a non blocking (`LastfmWebApiImpl`) implementations

- Observar o resultado de executar IO na _main thread_:
  - Exemplo: pedido HTTP bloqueante via `URL` (`LastfmWebApiBlocking`)
  - [NetworkOnMainThreadException](https://developer.android.com/reference/android/os/NetworkOnMainThreadException)
- Distinção entre idioma Sync _versus_ Async:
  - _Sync_: Resultado `=` Retorno do método `=>` Conclusão da execução do método
  - _Async_: Resultado `!=` Retorno do método

- Projeto Http *refactored*
  - Isolar os o código que trata dos pedidos Http na classe `HttpRequests`
  - A `MainActivity` passa a interagir diretamente com o ViewModel e não com a implementação de `LastfmWebApi`.

---

**Recursos**
  
- [Código da aula]
  - [Commit 1](https://github.com/isel-leic-pdm/PDM-1920-LI51N/commit/a77311be9fb9c4155e59a26520642a540152ff64)
  - [Commit 2](https://github.com/isel-leic-pdm/PDM-1920-LI51N/commit/03ba4f0e88e94ddf05de4c048304efba5010c3ae)

---

# Aula 13 - Aula prática

_23-10-2019 (20:00/23h00 - G.0.08)_

- Aula prática de apoio à realização do 1º trabalho prático.

---
