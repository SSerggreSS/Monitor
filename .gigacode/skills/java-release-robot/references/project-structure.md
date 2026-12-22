# Каркас Java-робота

Справочник для случая, когда в проекте ещё нет своей структуры проверок.
Если структура уже есть — используй её, а отсюда бери только идеи.
Пакеты и имена ниже — пример; подставь реальные пакеты проекта.

## Структура пакетов

```
src/main/java/<root>/monitor/
├── MonitorApp.java          — точка входа и меню выбора проверок
├── config/AppConfig.java    — настройки из переменных окружения
├── check/
│   ├── Check.java           — интерфейс проверки
│   ├── CheckResult.java     — результат проверки
│   ├── CheckContext.java    — то, что передаётся в проверку
│   ├── CheckRegistry.java   — список доступных проверок
│   ├── UiCheck.java         — общая обвязка UI-проверки (контекст, trace)
│   └── checks/              — сами проверки
├── ui/                      — Page Objects
└── report/HtmlReport.java   — HTML-отчёт
```

## Maven

Зависимость Playwright for Java:

```xml
<dependency>
  <groupId>com.microsoft.playwright</groupId>
  <artifactId>playwright</artifactId>
  <version><!-- версия из pom.xml проекта --></version>
</dependency>
```

Версию не меняй без просьбы. Официальная документация на декабрь 2026
показывает `1.65.2`, но в проекте может стоять другая — ориентируйся на
`pom.xml`.

Запуск приложения через Maven:

```xml
<plugin>
  <groupId>org.codehaus.mojo</groupId>
  <artifactId>exec-maven-plugin</artifactId>
  <version>3.5.0</version>
  <configuration>
    <mainClass>ru.company.monitor.MonitorApp</mainClass>
  </configuration>
</plugin>
```

```bash
mvn -q compile exec:java
```

Толстый исполняемый jar (shade/assembly) для Playwright просто так не
собирай: драйвер и браузеры лежат отдельно. Запуск через Maven или из IDE
надёжнее.

## Интерфейс проверки

```java
package ru.company.monitor.check;

public interface Check {
    /** Стабильный id: латиница, цифры, дефис. Используется в именах файлов. */
    String id();

    /** Название пункта в меню и отчёте. */
    String title();

    CheckResult run(CheckContext ctx) throws Exception;
}
```

```java
package ru.company.monitor.check;

import java.nio.file.Path;
import java.time.Duration;
import java.util.List;

public record CheckResult(
        String checkId,
        String title,
        Status status,
        String message,
        List<String> steps,
        Path screenshot,
        Path trace,
        Duration duration
) {
    public enum Status { PASSED, FAILED, ERROR }

    public static CheckResult passed(Check check, List<String> steps, Duration duration) {
        return new CheckResult(check.id(), check.title(), Status.PASSED, "", steps, null, null, duration);
    }

    public static CheckResult failed(Check check, String message, List<String> steps,
                                     Path screenshot, Path trace, Duration duration) {
        return new CheckResult(check.id(), check.title(), Status.FAILED, message, steps,
                screenshot, trace, duration);
    }

    public static CheckResult error(Check check, String message, List<String> steps, Duration duration) {
        return new CheckResult(check.id(), check.title(), Status.ERROR, message, steps, null, null, duration);
    }
}
```

```java
package ru.company.monitor.check;

import com.microsoft.playwright.Browser;
import com.microsoft.playwright.Playwright;
import ru.company.monitor.config.AppConfig;

import java.nio.file.Path;

public record CheckContext(
        Playwright playwright,
        Browser browser,
        AppConfig config,
        Path artifactsDir
) {}
```

```java
package ru.company.monitor.config;

public record AppConfig(String baseUrl, boolean headless, double timeoutMs) {

    public static AppConfig fromEnv() {
        String url = System.getenv().getOrDefault("MONITOR_URL", "http://localhost:8080");
        boolean headless = !"false".equalsIgnoreCase(
                System.getenv().getOrDefault("MONITOR_HEADLESS", "true"));
        double timeout = Double.parseDouble(
                System.getenv().getOrDefault("MONITOR_TIMEOUT_MS", "15000"));
        return new AppConfig(url, headless, timeout);
    }
}
```

Логин и пароль тоже бери из переменных окружения (`MONITOR_USER`,
`MONITOR_PASSWORD`) или из файла вне репозитория. В коде и в `pom.xml` их
быть не должно.

## Реестр и меню выбора

```java
package ru.company.monitor.check;

import ru.company.monitor.check.checks.BackgroundProcessesCheck;
import ru.company.monitor.check.checks.FiltersCheck;
import ru.company.monitor.check.checks.ServicesStatusCheck;

import java.util.List;

public final class CheckRegistry {
    private CheckRegistry() {}

    public static List<Check> all() {
        return List.of(
                new ServicesStatusCheck(),
                new BackgroundProcessesCheck(),
                new FiltersCheck()
        );
    }
}
```

```java
package ru.company.monitor;

import com.microsoft.playwright.Browser;
import com.microsoft.playwright.BrowserType;
import com.microsoft.playwright.Playwright;
import ru.company.monitor.check.*;
import ru.company.monitor.config.AppConfig;
import ru.company.monitor.report.HtmlReport;

import java.nio.file.Path;
import java.time.Duration;
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;
import java.util.ArrayList;
import java.util.List;
import java.util.Scanner;

public class MonitorApp {

    public static void main(String[] args) throws Exception {
        AppConfig config = AppConfig.fromEnv();
        List<Check> selected = selectChecks(CheckRegistry.all());
        if (selected.isEmpty()) {
            System.out.println("Пункты не выбраны.");
            return;
        }

        String runId = LocalDateTime.now().format(DateTimeFormatter.ofPattern("yyyy-MM-dd_HH-mm-ss"));
        Path outDir = Path.of("target", "checks-report", runId);
        List<CheckResult> results = new ArrayList<>();

        try (Playwright playwright = Playwright.create()) {
            Browser browser = playwright.chromium().launch(
                    new BrowserType.LaunchOptions().setHeadless(config.headless()));
            try {
                CheckContext ctx = new CheckContext(playwright, browser, config, outDir);
                for (Check check : selected) {
                    long started = System.nanoTime();
                    CheckResult result;
                    try {
                        result = check.run(ctx);
                    } catch (Exception e) {
                        String msg = e.getMessage() == null ? e.toString() : e.getMessage();
                        result = CheckResult.error(check, msg, List.of(),
                                Duration.ofNanos(System.nanoTime() - started));
                    }
                    results.add(result);
                    System.out.printf("[%s] %s%s%n", result.status(), check.title(),
                            result.message().isBlank() ? "" : " — " + result.message());
                }
            } finally {
                browser.close();
            }
        }

        Path report = HtmlReport.write(outDir, results);
        System.out.println("Отчёт: " + report.toAbsolutePath());

        boolean failed = results.stream().anyMatch(r -> r.status() != CheckResult.Status.PASSED);
        if (failed) {
            System.exit(1);
        }
    }

    private static List<Check> selectChecks(List<Check> all) {
        Scanner in = new Scanner(System.in);
        while (true) {
            System.out.println("Выберите пункты проверки (номера через пробел, 0 — все, пусто — выход):");
            for (int i = 0; i < all.size(); i++) {
                System.out.printf("  %d. %s%n", i + 1, all.get(i).title());
            }
            System.out.print("> ");
            String line = in.nextLine().trim();
            if (line.isEmpty()) {
                return List.of();
            }
            if ("0".equals(line) || "all".equalsIgnoreCase(line)) {
                return all;
            }
            List<Check> selected = new ArrayList<>();
            for (String token : line.split("[,\\s]+")) {
                try {
                    int idx = Integer.parseInt(token);
                    if (idx >= 1 && idx <= all.size()) {
                        selected.add(all.get(idx - 1));
                    } else {
                        System.out.println("Нет пункта " + idx);
                    }
                } catch (NumberFormatException ignored) {
                    System.out.println("Не число: " + token);
                }
            }
            if (!selected.isEmpty()) {
                return selected;
            }
        }
    }
}
```

Если в проекте уже есть меню (консольное, Swing или JavaFX) — добавляй
пункт туда, а не создавай второе меню.

## Общая обвязка UI-проверки

Чтобы не повторять в каждой проверке создание контекста, trace и
скриншота, удобно вынести это в базовый класс:

```java
package ru.company.monitor.check;

import com.microsoft.playwright.BrowserContext;
import com.microsoft.playwright.Page;
import com.microsoft.playwright.PlaywrightException;
import com.microsoft.playwright.Tracing;
import com.microsoft.playwright.assertions.PlaywrightAssertions;

import java.nio.file.Files;
import java.nio.file.Path;
import java.time.Duration;
import java.util.ArrayList;
import java.util.List;

public abstract class UiCheck implements Check {

    @Override
    public CheckResult run(CheckContext ctx) throws Exception {
        long started = System.nanoTime();
        List<String> steps = new ArrayList<>();
        Path outDir = ctx.artifactsDir();
        Files.createDirectories(outDir);
        Path screenshot = outDir.resolve(id() + "-failure.png");
        Path trace = outDir.resolve(id() + "-trace.zip");

        BrowserContext context = ctx.browser().newContext(
                new com.microsoft.playwright.Browser.NewContextOptions()
                        .setViewportSize(1440, 900)
                        .setLocale("ru-RU"));
        context.setDefaultTimeout(ctx.config().timeoutMs());
        context.tracing().start(new Tracing.StartOptions()
                .setScreenshots(true)
                .setSnapshots(true)
                .setSources(true));

        Page page = context.newPage();
        try {
            execute(page, ctx, steps);
            context.tracing().stop(new Tracing.StopOptions().setPath(trace));
            return CheckResult.passed(this, steps, Duration.ofNanos(System.nanoTime() - started));
        } catch (AssertionError | PlaywrightException e) {
            try {
                page.screenshot(new Page.ScreenshotOptions()
                        .setPath(screenshot)
                        .setFullPage(true));
            } catch (RuntimeException ignored) {
                // страница уже закрыта — скриншота не будет
            }
            try {
                context.tracing().stop(new Tracing.StopOptions().setPath(trace));
            } catch (RuntimeException ignored) {
                // trace уже остановлен
            }
            return CheckResult.failed(this, e.getMessage(), steps, screenshot, trace,
                    Duration.ofNanos(System.nanoTime() - started));
        } finally {
            context.close();
        }
    }

    protected abstract void execute(Page page, CheckContext ctx, List<String> steps);
}
```

Если проект уже использует JUnit 5 для проверок, можно не изобретать
`Check`, а связать меню с `@Test`-методами через `Launcher` JUnit, но
тогда отчёт по умолчанию — Surefire; всё остальное (trace, скриншоты,
выбор пунктов) остаётся таким же.
