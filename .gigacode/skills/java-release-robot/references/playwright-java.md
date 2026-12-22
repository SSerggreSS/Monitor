# Playwright for Java: рабочие приёмы

Сверяй синтаксис с версией Playwright из `pom.xml`: API может отличаться
между крупными версиями.

## Установка браузеров

Зависимость Maven:

```xml
<dependency>
  <groupId>com.microsoft.playwright</groupId>
  <artifactId>playwright</artifactId>
  <version>1.65.2</version>
</dependency>
```

При первом запуске Playwright скачивает браузеры. Если этого не произошло
или нужен только Chromium:

```bash
mvn exec:java -Dexec.mainClass=com.microsoft.playwright.CLI -Dexec.args="install chromium"
```

В PowerShell кавычки вокруг аргументов могут понадобиться другие:

```powershell
mvn exec:java "-Dexec.mainClass=com.microsoft.playwright.CLI" "-Dexec.args=install chromium"
```

## Запуск браузера, контекст, страница

```java
try (Playwright playwright = Playwright.create()) {
    Browser browser = playwright.chromium().launch(
            new BrowserType.LaunchOptions().setHeadless(true));
    BrowserContext context = browser.newContext(
            new Browser.NewContextOptions()
                    .setViewportSize(1440, 900)
                    .setLocale("ru-RU"));
    Page page = context.newPage();
    page.navigate("https://monitor.example.local/services");
    context.close();
}
```

- `chromium()`, `firefox()`, `webkit()` — движки. Для внутренней системы
  обычно достаточно Chromium.
- `setHeadless(false)` — только для отладки.
- Один `BrowserContext` — одна независимая сессия (свои cookies и
  хранилище). Не переиспользуй контекст между проверками.

## Локаторы

Предпочтение — от лучшего к худшему:

```java
page.getByRole(AriaRole.BUTTON, new Page.GetByRoleOptions().setName("Обновить"));
page.getByLabel("Статус");
page.getByTestId("service-status");
page.getByText("Сервис оплаты", new Page.GetByTextOptions().setExact(true));
page.locator("[data-testid='services-table'] tbody tr");
```

- Точный текст: `setExact(true)`, иначе `getByText` ищет подстроку.
- Область поиска сужай контейнером:

```java
Locator row = page.locator("[data-testid='services-table'] tbody tr")
        .filter(new Locator.FilterOptions().setHasText("Сервис оплаты"));
```

- Не используй XPath, если есть роль, подпись, test id или текст.
- `.first()` — крайний случай: если элементов несколько, скорее всего
  селектор неточный.

## Веб-assertions и ожидания

Импорт:

```java
import static com.microsoft.playwright.assertions.PlaywrightAssertions.assertThat;
```

Примеры:

```java
assertThat(page.getByTestId("service-status")).hasText("Работает");
assertThat(page.getByTestId("service-status")).isVisible();
assertThat(page.locator("[data-testid='services-row']")).hasCount(5);
assertThat(page.getByTestId("table-loader")).isHidden();
assertThat(page).hasTitle("Мониторинг");
```

- Assertions сами ждут до таймаута (`context.setDefaultTimeout(...)`).
  Поэтому `Thread.sleep` не нужен.
- `isHidden()` проходит и когда элемента нет, и когда он скрыт.
- Проверка отсутствия строк: `assertThat(rows).hasCount(0)`.
- Ожидание конкретного ответа сервера:

```java
Response response = page.waitForResponse(
        r -> r.url().contains("/api/services") && r.status() == 200,
        () -> page.getByRole(AriaRole.BUTTON,
                new Page.GetByRoleOptions().setName("Обновить")).click());
```

- Ожидание навигации и загрузки:

```java
page.waitForLoadState(LoadState.NETWORKIDLE);
```

Используй это осознанно: `networkidle` на страницах с постоянным
опросом сервера может не наступить. Надёжнее ждать конкретный элемент
или ответ.

## Формы и выпадающие списки

```java
page.getByLabel("Статус").selectOption("Ошибка");                 // по value
page.getByLabel("Статус").selectOption(new SelectOption().setLabel("Ошибка")); // по тексту
page.getByLabel("Поиск").fill("оплата");
page.getByRole(AriaRole.BUTTON, new Page.GetByRoleOptions().setName("Применить")).click();
```

## Аутентификация

Если вход нужен до проверки:

```java
page.navigate(baseUrl + "/login");
page.getByLabel("Логин").fill(System.getenv("MONITOR_USER"));
page.getByLabel("Пароль").fill(System.getenv("MONITOR_PASSWORD"));
page.getByRole(AriaRole.BUTTON, new Page.GetByRoleOptions().setName("Войти")).click();
assertThat(page).hasURL(baseUrl + "/");
```

Чтобы не входить перед каждой проверкой, можно сохранить состояние
сессии один раз и переиспользовать:

```java
context.storageState(new BrowserContext.StorageStateOptions()
        .setPath(Path.of("target", "auth-state.json")));

// в новой проверке:
BrowserContext ctx = browser.newContext(new Browser.NewContextOptions()
        .setStorageStatePath(Path.of("target", "auth-state.json")));
```

Файл состояния содержит токены — не коммить его (он в `target/`).

## Если вход через отдельную форму/SSO

- Сначала пройди вход вручную и найди устойчивый признак успешного
  входа (URL, заголовок, элемент меню).
- Если форма в iframe:

```java
FrameLocator frame = page.frameLocator("iframe#login-frame");
frame.getByLabel("Логин").fill(user);
```

## Вкладки и всплывающие окна

```java
Page popup = page.waitForPopup(() -> page.getByRole(AriaRole.LINK,
        new Page.GetByRoleOptions().setName("Открыть отчёт")).click());
popup.waitForLoadState();
```

Диалоги `alert`/`confirm` по умолчанию закрываются автоматически
(Playwright нажимает Cancel); если нужен OK:

```java
page.onDialog(dialog -> dialog.accept());
```

## HTTP-проверки без браузера

```java
APIRequestContext api = playwright.request().newContext(
        new APIRequest.NewContextOptions()
                .setBaseURL(ctx.config().baseUrl())
                .setExtraHTTPHeaders(Map.of("Accept", "application/json")));

APIResponse response = api.get("/actuator/health");
assertThat(response).isOK();
String body = response.text();
```

Если нужен токен авторизации, передавай его заголовком из переменной
окружения, а не из кода. Для `POST` с JSON:

```java
APIResponse response = api.post("/api/filter", RequestOptions.create()
        .setData(Map.of("status", "ERROR")));
```

## Скриншоты, видео, trace

```java
page.screenshot(new Page.ScreenshotOptions()
        .setPath(Path.of("target", "failure.png"))
        .setFullPage(true));

BrowserContext context = browser.newContext(new Browser.NewContextOptions()
        .setRecordVideoDir(Path.of("target", "video")));

context.tracing().start(new Tracing.StartOptions()
        .setScreenshots(true)
        .setSnapshots(true)
        .setSources(true));
// ... шаги проверки ...
context.tracing().stop(new Tracing.StopOptions()
        .setPath(Path.of("target", "trace.zip")));
```

Посмотреть trace:

```bash
mvn exec:java -Dexec.mainClass=com.microsoft.playwright.CLI -Dexec.args="show-trace target/trace.zip"
```

## Многопоточность

`Playwright`, `Browser`, `BrowserContext` и `Page` не потокобезопасны.
Если проверки запускаются параллельно, создавай отдельный экземпляр
`Playwright` в каждом потоке. Для ручного робота последовательный запуск
проще и надёжнее.

## Типичные ошибки

| Ошибка | Причина | Что делать |
|---|---|---|
| `TimeoutError: locator.click: Timeout ...` | Элемент не появился, неверный локатор, не тот экран | Открой trace, проверь локатор и предусловия (авторизацию, раздел) |
| `strict mode violation: locator resolved to N elements` | Локатор нашёл несколько элементов | Сузь контейнером или `filter(...)`, не лечи `.first()` без разбора |
| `Element is not visible` / `not enabled` | Элемент перекрыт, скрыт, задизейблен | Дождись исчезновения загрузки или доступности кнопки |
| Браузер не установлен / не найден | Не выполнялась установка браузеров | Запусти CLI `install chromium` (см. выше) |
| `TargetClosedError` | Страница или контекст закрыты раньше времени | Проверь `try/finally` и порядок закрытия |
| Пустая таблица после фильтра | Не дождались обновления или применён не тот фильтр | Жди исчезновения индикатора загрузки и проверяй assertion по строкам |
| Тест падает на стенде, но проходит вручную | Другая учётка, другой URL, медленный стенд | Проверь конфигурацию и увеличь таймаут через конфиг, а не `sleep` |

## Полезные ссылки

- Документация: https://playwright.dev/java/docs/intro
- API: https://playwright.dev/java/docs/api/class-playwright
- Локаторы: https://playwright.dev/java/docs/locators
- Assertions: https://playwright.dev/java/docs/test-assertions
- Trace viewer: https://playwright.dev/java/docs/trace-viewer-intro
