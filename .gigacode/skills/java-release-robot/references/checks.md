# Сценарии проверок

Проверки запускаются вручную: оператор выбирает пункты в меню. Каждая
проверка должна быть самостоятельной (сама открывает нужный раздел,
авторизуется при необходимости) и оставлять понятный след в отчёте.

## 1. Статусы и состояние сервисов

### Через веб-интерфейс

Шаги из ТЗ обычно выглядят так: открыть раздел «Сервисы», дождаться
загрузки, проверить список и статусы, убедиться, что время обновления
актуально.

```java
public class ServicesStatusCheck extends UiCheck {

    @Override public String id() { return "services-status"; }

    @Override public String title() { return "Статусы сервисов"; }

    @Override
    protected void execute(Page page, CheckContext ctx, List<String> steps) {
        page.navigate(ctx.config().baseUrl() + "/services");
        steps.add("Открыт раздел «Сервисы»");

        assertThat(page.getByTestId("services-table")).isVisible();

        Locator rows = page.locator("[data-testid='services-table'] tbody tr");
        int count = rows.count();
        assertTrue(count > 0, "Список сервисов пуст");
        steps.add("В списке сервисов: " + count);

        for (int i = 0; i < count; i++) {
            Locator row = rows.nth(i);
            String name = row.getByTestId("service-name").innerText().trim();
            String status = row.getByTestId("service-status").innerText().trim();
            steps.add(name + ": " + status);

            // Ожидаемые статусы бери из ТЗ или конфигурации.
            assertTrue(
                    status.equals("Работает") || status.equals("Активен"),
                    "Сервис «" + name + "» в недопустимом состоянии: «" + status + "»");
        }
    }
}
```

Правила:

- Проверяй именно то, что видит оператор в интерфейсе, а не только
  отсутствие ошибки на странице.
- Пустой статус, «нет данных», прочерк, «неизвестно» — не «работает».
- Если сервисы должны быть запущены не все (например, часть отключена по
  регламенту), список допустимых состояний заводи в конфигурации или
  делай отдельные проверки, а не «всё зелёное».
- Если в интерфейсе есть время последнего обновления, проверь, что оно не
  старше допустимого (порог — в ТЗ; парсинг даты зависит от формата
  стенда).

### Через health-эндпоинт

Если у сервиса есть HTTP-проверка статуса, дополняй ею UI-проверку:

```java
APIRequestContext api = ctx.playwright().request().newContext(
        new APIRequest.NewContextOptions().setBaseURL(ctx.config().baseUrl()));
APIResponse response = api.get("/api/health");
assertThat(response).isOK();
String body = response.text();
steps.add("GET /api/health -> " + response.status());
```

Один сервис может отдавать `200`, но писать в теле `{"status":"DOWN"}` —
если в ТЗ есть требование к телу, проверяй и его.

## 2. Фоновые процессы

### Если процессы видны в интерфейсе

Проверяй как обычный раздел: найти процесс по имени, проверить статус,
время работы/обновления. Не дублируй проверку ОС, если ТЗ описывает её
через веб-интерфейс.

### Если проверять нужно ОС

Windows (PowerShell, без локализованных подписей — сравниваем значение
`Status`):

```java
private static boolean windowsServiceRunning(String serviceName) throws Exception {
    Process p = new ProcessBuilder(
            "powershell", "-NoProfile", "-Command",
            "(Get-Service -Name '" + serviceName + "').Status")
            .redirectErrorStream(true)
            .start();
    if (!p.waitFor(10, TimeUnit.SECONDS)) {
        p.destroyForcibly();
        throw new IllegalStateException("Get-Service не ответил за 10 с");
    }
    String out = new String(p.getInputStream().readAllBytes(), StandardCharsets.UTF_8).trim();
    return out.equalsIgnoreCase("Running");
}
```

Linux:

```java
private static boolean systemdServiceActive(String unit) throws Exception {
    Process p = new ProcessBuilder("systemctl", "is-active", unit)
            .redirectErrorStream(true)
            .start();
    if (!p.waitFor(10, TimeUnit.SECONDS)) {
        p.destroyForcibly();
        throw new IllegalStateException("systemctl не ответил за 10 с");
    }
    String out = new String(p.getInputStream().readAllBytes(), StandardCharsets.UTF_8).trim();
    return p.exitValue() == 0 && out.equals("active");
}
```

Java-процесс по имени (Java 9+):

```java
boolean running = ProcessHandle.allProcesses()
        .anyMatch(ph -> ph.info().commandLine()
                .map(cmd -> cmd.contains("my-agent"))
                .orElse(false));
```

Ограничения:

- `ProcessHandle` может не видеть командную строку чужих процессов без
  прав администратора — не считай это падением проверки, а сообщи, что
  процесс не найден/недоступен.
- Имя службы/юнита, путь к процессу, порог по числу экземпляров бери из
  конфигурации, не хардкодь.
- После команды ОС обязательно таймаут и закрытие потоков процесса.

## 3. Работа фильтров

Минимальный набор для фильтра в таблице/списке:

1. Открыть раздел, дождаться загрузки таблицы.
2. Запомнить исходное количество строк (или значение счётчика «Всего: N»).
3. Применить фильтр.
4. Дождаться окончания обновления (исчезновение индикатора загрузки,
   появление ожидаемого количества строк).
5. Проверить, что **каждая** видимая строка соответствует фильтру.
6. Проверить счётчик/количество строк, если он есть.
7. Очистить/сбросить фильтр и убедиться, что вернулось исходное
   состояние.
8. Отдельно: фильтр без результатов (пустая таблица или сообщение «ничего
   не найдено»).
9. Отдельно: сочетание двух фильтров (если они есть в ТЗ).

Пример:

```java
Locator rows = page.locator("[data-testid='orders-table'] tbody tr");
Locator loader = page.getByTestId("table-loader");

assertThat(loader).isHidden();
int baseline = rows.count();
assertTrue(baseline > 0, "Таблица пуста до применения фильтра");
steps.add("Строк до фильтра: " + baseline);

page.getByLabel("Статус").selectOption(new SelectOption().setLabel("Ошибка"));
assertThat(loader).isHidden();

int filtered = rows.count();
assertTrue(filtered > 0, "После фильтра «Ошибка» нет строк");
for (int i = 0; i < filtered; i++) {
    assertThat(rows.nth(i).getByTestId("status")).hasText("Ошибка");
}
steps.add("Строк после фильтра: " + filtered);

page.getByRole(AriaRole.BUTTON, new Page.GetByRoleOptions().setName("Сбросить")).click();
assertThat(loader).isHidden();
assertThat(rows).hasCount(baseline);
steps.add("Фильтр сброшен, строк: " + baseline);
```

Нюансы:

- `rows.count()` — мгновенное значение, а не ожидание. Поэтому перед ним
  обязательно дождись состояния таблицы через assertion (`hasCount`,
  `isHidden` у лоадера) или `waitForResponse`.
- Если есть пагинация, сравнивай общий счётчик, а не число строк на
  странице.
- Локатор строки объявляй один раз: Playwright пересчитывает локатор при
  каждом обращении, поэтому `rows` после фильтра возвращает новые строки.
- Текст в ячейке может содержать пробелы и переносы — сравнивай через
  `hasText` или обрезай `innerText().trim()`.

## 4. Оформление проверки

- Один файл — одна проверка или одна логическая группа (если в ТЗ так
  принято).
- В `steps` пиши, что реально сделано, с данными: «Сервис оплаты:
  Работает», «Строк после фильтра: 4». Это главный источник информации в
  отчёте.
- Сообщение об ошибке должно называть элемент/значение: не «assertion
  failed», а «Сервис «Оплата» в состоянии «Остановлен»».
- Не делай проверку зависимой от порядка запуска других проверок.
