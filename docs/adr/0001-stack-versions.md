# ADR 0001. Фиксация версий стека polka

- **Статус:** принято
- **Дата:** 2026-12-31
- **Фаза:** 0 (фундамент)

## Контекст

Дорожная карта `polka` определяет стек по областям: Kotlin на JVM, Gradle с Kotlin DSL и каталогом версий `libs.versions.toml`, SQLite одним файлом с FTS5, CLI на clikt, MCP SDK с stdio-транспортом, тесты на JUnit 5, разбор PDF через Apache PDFBox. Конкретные версии и координаты артефактов намеренно не закреплены и вынесены на фазу 0 с требованием оформить решение в `polka/docs/adr/`.

Ограничения проекта: Windows, только локальная работа, бюджет до 5 часов в неделю, Docker не используется до фазы 5. Нужен единый список версий, чтобы сборка была воспроизводимой, а обновления не превращались в ручной перебор всего стека («yak-shaving на инфраструктуре» — риск из дорожной карты).

## Решение

Зафиксированы следующие версии (даты релизов — на дату принятия ADR):

| Область | Координаты | Версия | Дата релиза |
|---|---|---|---|
| Kotlin (stdlib, плагин JVM) | `org.jetbrains.kotlin:kotlin-stdlib`, плагин `org.jetbrains.kotlin.jvm` | 2.4.0 | 2026-06-03 |
| Gradle (wrapper) | wrapper, Kotlin DSL | 9.5.0 | 2026-04-28 |
| JVM toolchain | Java (LTS) | 21 | 2023-09-19 |
| CLI | `com.github.ajalt.clikt:clikt` | 5.1.0 | 2026-01-16 |
| Хранилище | `org.xerial:sqlite-jdbc` (встроенная SQLite 3.53.0) | 3.53.0.0 | 2026-04-14 |
| Сериализация | `org.jetbrains.kotlinx:kotlinx-serialization-json`, плагин `org.jetbrains.kotlin.plugin.serialization` | 1.11.0 (плагин 2.4.0) | 2026-04-09 |
| MCP | `io.modelcontextprotocol:kotlin-sdk` | 0.13.0 | 2026-06-02 |
| Тесты | `org.junit:junit-bom`, `org.junit.jupiter:junit-jupiter` | 5.14.4 | 2026-04-26 |
| PDF | `org.apache.pdfbox:pdfbox` | 3.0.6 | 2026-03-06 |
| TOML | `org.tomlj:tomlj` | 1.1.0 | 2022-10-18 |

Ключевые обоснования:

- **Kotlin 2.4.0 + Gradle 9.5.0 + JVM 21** — Kotlin 2.4.0 протестирован с Gradle 7.6.3–9.5.0 и штатно собирает под JVM 21; Gradle 9.5.0 работает на JVM 17–27. Gradle 9.5.1 не используется: дата его релиза расходится в источниках.
- **TOML-парсер — tomlj 1.1.0.** Чистый Java-парсер TOML 1.0, не зависит от версии Kotlin и от kotlinx.serialization; байткод совместим с любым JVM 21-проектом на Kotlin 2.4.0. Прост в подключении: одна зависимость без компиляторных плагинов.
- **MCP — официальный Kotlin SDK 0.13.0.** Kotlin-идиоматичен (корутины, stdio-транспорт `StdioClientTransport` и серверный stdio), совпадает с языком проекта. Статус 0.x (pre-1.0), поэтому версия жёстко фиксируется в каталоге, а на старте фазы 2 (MCP-сервер) её нужно перепроверить вместе с актуальным модулем клиента/сервера.
- **JUnit — 5.14.4.** Дорожная карта требует JUnit 5; 5.14.4 — последний выпуск ветки JUnit 5. JUnit 6 — новый major (baseline Java 17+ и Kotlin 2.2+), миграционный риск без выгоды для проекта.
- **kotlinx.serialization 1.11.0** (собран на Kotlin 2.3.20) и **clikt 5.1.0** (собран на Kotlin 2.3.0) — должны работать с Kotlin 2.4.0; это проверяется первой сборкой (`gradlew build`).
- **sqlite-jdbc 3.53.0.0** — нативные библиотеки собраны с `SQLITE_ENABLE_FTS5`; наличие FTS5 подтверждается запросом `PRAGMA compile_options;`.
- **PDFBox 3.0.6** — актуальная ветка 3.x (ветка 2.0.x — legacy), требует Java 8+.

### Каталог версий (`gradle/libs.versions.toml`)

Готовый блок для переноса в репозиторий проекта:

```toml
[versions]
kotlin = "2.4.0"
gradle = "9.5.0" # справочно; фактически — gradle/wrapper/gradle-wrapper.properties
jvmToolchain = "21"
clikt = "5.1.0"
sqliteJdbc = "3.53.0.0"
kotlinxSerialization = "1.11.0"
mcpKotlinSdk = "0.13.0"
pdfbox = "3.0.6"
tomlj = "1.1.0"
junit = "5.14.4"

[libraries]
clikt = { module = "com.github.ajalt.clikt:clikt", version.ref = "clikt" }
sqlite-jdbc = { module = "org.xerial:sqlite-jdbc", version.ref = "sqliteJdbc" }
kotlinx-serialization-json = { module = "org.jetbrains.kotlinx:kotlinx-serialization-json", version.ref = "kotlinxSerialization" }
mcp-kotlin-sdk = { module = "io.modelcontextprotocol:kotlin-sdk", version.ref = "mcpKotlinSdk" }
pdfbox = { module = "org.apache.pdfbox:pdfbox", version.ref = "pdfbox" }
tomlj = { module = "org.tomlj:tomlj", version.ref = "tomlj" }
junit-bom = { module = "org.junit:junit-bom", version.ref = "junit" }
junit-jupiter = { module = "org.junit.jupiter:junit-jupiter", version.ref = "junit" }

[plugins]
kotlin-jvm = { id = "org.jetbrains.kotlin.jvm", version.ref = "kotlin" }
kotlin-serialization = { id = "org.jetbrains.kotlin.plugin.serialization", version.ref = "kotlin" }
```

## Альтернативы

| Альтернатива | Почему не выбрана |
|---|---|
| **ktoml 0.7.1** (`com.akuleshov7:ktoml-core`, `ktoml-source`, 2025-08) вместо tomlj | Kotlin-идиоматичен, но версия pre-1.0, зависимость от `kotlinx-serialization` связывает парсер с версиями Kotlin и сериализации; реальная совместимость с Kotlin 2.4.0 не подтверждена. Для чтения конфигурации это лишняя связность. |
| **Java MCP SDK** `io.modelcontextprotocol.sdk:mcp` вместо Kotlin SDK | Зрелее, но Java-идиоматичен (другой стиль API и типов) в Kotlin-проекте; официальный Kotlin SDK покрывает нужный сценарий (stdio-клиент/сервер), использует корутины и соответствует остальному стеку. |
| **JUnit 6** (6.0.0 — 2025-09-30; 6.1.0 — 2026-05-19) вместо JUnit 5.14.4 | Дорожная карта требует JUnit 5; JUnit 6 — новый major с новыми требованиями к платформе и риском несовместимости плагинов/инструментов без выгоды на текущем этапе. |
| **Gradle 9.5.1** вместо 9.5.0 | Дата релиза в источниках расходится; берём выпуск с однозначной датой — 9.5.0. |
| **PDFBox 2.0.x** вместо 3.0.6 | Ветка 2.0.x — legacy; 3.x — актуальная линия развития, Java 8+ и совместимость с JVM 21 сохранены. |

## Последствия

- Все версии собраны в одном файле `gradle/libs.versions.toml`; обновления выполняются отдельными задачами и не смешиваются с функциональными изменениями.
- Диапазон совместимости закреплён: Kotlin 2.4.0 ↔ Gradle 9.5.0 ↔ JVM 21; обновление любого из трёх элементов — пересмотр этого ADR.
- Tomlj и Java MCP SDK не подключаются; при выявлении ограничений tomlj (например, нужен кодогенерируемый маппинг в data-классы) переход на ktoml оформляется отдельным ADR.
- MCP Kotlin SDK 0.13.0 — pre-1.0: при старте фазы 2 (MCP-сервер) версия и точный модуль (`kotlin-sdk-server` / `kotlin-sdk-client`) перепроверяются; breaking changes между minor-версиями ожидаемы, поэтому MCP-адаптер изолируется от остального кода.
- Первая сборка в задаче SCAFFOLD_GRADLE проверяет сборку с Kotlin 2.4.0 библиотек, собранных на Kotlin 2.3.x (clikt, kotlinx.serialization, kotlin-sdk), и наличие FTS5 в sqlite-jdbc; при проблеме — фиксация блокера и отдельное решение об откате/обновлении.
- Переход на JUnit 6 — отдельное решение (ADR) в будущем, когда экосистема инструментов будет к нему готова.
