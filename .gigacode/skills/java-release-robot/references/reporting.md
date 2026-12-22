# Отчёт и артефакты по умолчанию

Робот запускается вручную, поэтому отчёт должен быть простым и понятным
без дополнительных библиотек. Если в проекте уже есть свой отчёт —
используй его.

## Куда складывать

```
target/checks-report/<yyyy-MM-dd_HH-mm-ss>/
├── report.html
├── services-status-trace.zip
├── services-status-failure.png
└── ...
```

Имя папки — дата и время запуска; при повторном запуске ничего не
перезаписывается. Каталог `target/` в `.gitignore`.

## HTML-отчёт

```java
package ru.company.monitor.report;

import ru.company.monitor.check.CheckResult;

import java.io.IOException;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Path;
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;
import java.util.List;

public final class HtmlReport {
    private HtmlReport() {}

    public static Path write(Path outDir, List<CheckResult> results) throws IOException {
        Files.createDirectories(outDir);
        StringBuilder html = new StringBuilder();
        html.append("<!doctype html><html lang=\"ru\"><head><meta charset=\"utf-8\">")
                .append("<title>Отчёт проверок</title><style>")
                .append("body{font-family:Segoe UI,Arial,sans-serif;margin:24px;color:#1f2328}")
                .append("table{border-collapse:collapse;width:100%}")
                .append("th,td{border:1px solid #d0d7de;padding:8px;text-align:left;vertical-align:top}")
                .append("th{background:#f6f8fa}")
                .append(".PASSED{color:#1a7f37}.FAILED{color:#cf222e}.ERROR{color:#9a6700}")
                .append("pre{white-space:pre-wrap;margin:0}")
                .append("ol{margin:0;padding-left:20px}")
                .append("</style></head><body>");
        html.append("<h1>Отчёт проверок</h1>");
        html.append("<p>Сформирован: ")
                .append(escape(LocalDateTime.now()
                        .format(DateTimeFormatter.ofPattern("dd.MM.yyyy HH:mm:ss"))))
                .append("</p>");
        html.append("<table><thead><tr><th>Проверка</th><th>Статус</th><th>Время</th>")
                .append("<th>Шаги и ошибка</th><th>Артефакты</th></tr></thead><tbody>");

        for (CheckResult r : results) {
            html.append("<tr><td>").append(escape(r.title())).append("</td>")
                    .append("<td class=\"").append(r.status()).append("\">")
                    .append(r.status()).append("</td>")
                    .append("<td>").append(r.duration().toSeconds()).append(" с</td><td>");

            if (r.message() != null && !r.message().isBlank()) {
                html.append("<pre><strong>Ошибка:</strong> ")
                        .append(escape(r.message())).append("</pre>");
            }
            if (r.steps() != null && !r.steps().isEmpty()) {
                html.append("<ol>");
                for (String step : r.steps()) {
                    html.append("<li>").append(escape(step)).append("</li>");
                }
                html.append("</ol>");
            }
            html.append("</td><td>");

            if (r.screenshot() != null && Files.exists(r.screenshot())) {
                String name = r.screenshot().getFileName().toString();
                html.append("<a href=\"").append(escape(name))
                        .append("\" target=\"_blank\">скриншот</a><br>");
            }
            if (r.trace() != null && Files.exists(r.trace())) {
                String name = r.trace().getFileName().toString();
                html.append("<a href=\"").append(escape(name))
                        .append("\">trace</a>");
            }
            html.append("</td></tr>");
        }

        html.append("</tbody></table></body></html>");
        Path report = outDir.resolve("report.html");
        Files.writeString(report, html.toString(), StandardCharsets.UTF_8);
        return report;
    }

    private static String escape(String s) {
        if (s == null) {
            return "";
        }
        return s.replace("&", "&amp;")
                .replace("<", "&lt;")
                .replace(">", "&gt;")
                .replace("\"", "&quot;");
    }
}
```

Требования к отчёту:

- Экранируй весь текст из проверок и из страницы (`escape`), иначе
  сообщение об ошибке с `<` или `&` сломает HTML.
- Ссылки на скриншот и trace — относительные, файлы должны лежать в той
  же папке, что и `report.html`.
- Не вставляй в отчёт пароли, токены и содержимое cookies.
- В консоль дублируй короткую сводку: статус, название, сообщение.

## Как смотреть trace

```bash
mvn exec:java -Dexec.mainClass=com.microsoft.playwright.CLI -Dexec.args="show-trace target/checks-report/2026-12-23_10-15-00/services-status-trace.zip"
```

## Коды возврата

При ручном запуске приложение завершается с кодом `1`, если хотя бы одна
проверка не `PASSED`, и с `0`, если все прошли или пользователь вышел без
выбора. Это удобно для скриптов-обёрток, но расписание в проект не
добавляй.
