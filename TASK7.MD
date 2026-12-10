# Методическое пособие: Разработка модуля анализа заказов (order-manager)

> **Специальность:** 09.02.07 «Информационные системы и программирование»  
> **Демонстрационный экзамен:** Модуль 7 — Разработка модулей программного обеспечения  
> **Стек технологий:** Java 17 • Spring Boot 3.2.5 • Spring Data JPA • Thymeleaf • PostgreSQL • Maven  

---

## Содержание

- [1. Постановка задачи и требования ТЗ](#1-постановка-задачи-и-требования-тз)
- [2. Архитектура приложения](#2-архитектура-приложения)
- [3. Шаг 1. Создание проекта и структура файлов](#3-шаг-1-создание-проекта-и-структура-файлов)
- [4. Шаг 2. Конфигурация Maven (pom.xml)](#4-шаг-2-конфигурация-maven-pomxml)
- [5. Шаг 3. Подключение к PostgreSQL (application.properties)](#5-шаг-3-подключение-к-postgresql-applicationproperties)
- [6. Шаг 4. Создание модели данных (Order.java)](#6-шаг-4-создание-модели-данных-orderjava)
- [7. Шаг 5. Слой доступа к данным (OrderRepository.java)](#7-шаг-5-слой-доступа-к-данным-orderrepositoryjava)
- [8. Шаг 6. Контроллер и обработка ошибок (OrderController.java)](#8-шаг-6-контроллер-и-обработка-ошибок-ordercontrollerjava)
- [9. Шаг 7. Веб-интерфейс и подсветка поиска (index.html)](#9-шаг-7-веб-интерфейс-и-подсветка-поиска-indexhtml)
- [10. Шаг 8. Точка входа и запуск (OrderApplication.java)](#10-шаг-8-точка-входа-и-запуск-orderapplicationjava)
- [11. Отладка и проверка перед сдачей](#11-отладка-и-проверка-перед-сдачей)

---

## 1. Постановка задачи и требования ТЗ

Необходимо разработать программный веб-модуль **`order-manager`** для анализа информации о заказах клиентов из существующей базы данных PostgreSQL.

| Функция | Требуемое поведение системы |
| :--- | :--- |
| **Сортировка** | Пользователь выбирает поле сортировки (*Заказчик*, *Город*, *Сумма*) и направление (*По возрастанию*, *По убыванию*). После переключения радиокнопки таблица мгновенно перестраивается. |
| **Фильтрация** | Выбор клиента из выпадающего списка → нажатие кнопки **«Фильтровать»** → отображаются заказы только выбранного клиента. Кнопка **«Показать все»** сбрасывает фильтр. |
| **Поиск** | Ввод строки поиска → нажатие кнопки **«Найти»** → фильтрация строк и **выделение цветом** ячеек, содержащих совпадение. |
| **Статистика** | Для любой текущей выборки под таблицей отображается **общее количество заказов** и **общая сумма заказов**. |
| **Надёжность** | Применена обработка исключительных ситуаций (`try-catch`), выполнена отладка, приложение не завершается аварийно при сбоях БД или пустых данных. |

---

## 2. Архитектура приложения

Приложение построено по классическому архитектурному паттерну **MVC (Model – View – Controller)** с чётким разделением ответственности между слоями:

```text
[ Браузер (index.html) ] 
        │  1. HTTP-запрос (фильтр, поиск, сортировка)
        ▼
[ OrderController ]      ◄── Принимает параметры, ловит ошибки (try-catch), считает статистику
        │  2. Вызов метода репозитория
        ▼
[ OrderRepository ]      ◄── Выполняет нативный SQL-запрос с JOIN, WHERE, GROUP BY и ORDER BY
        │  3. Запрос к СУБД
        ▼
[ База данных PostgreSQL ] (таблицы: customer_orders, organizations, order_items)
```

* **Entity (`Order.java`)** — связывает Java-приложение с таблицей БД `customer_orders`.
* **Repository (`OrderRepository.java`)** — отвечает за получение, объединение и сортировку данных на стороне СУБД.
* **Controller (`OrderController.java`)** — связующее звено: обрабатывает нажатия кнопок, подсчитывает итоговые показатели и защищает программу от аварийного завершения.
* **View (`index.html`)** — HTML-страница с шаблонизатором **Thymeleaf**, которая отрисовывает таблицу и подсвечивает найденные ячейки.

---

## 3. Шаг 1. Создание проекта и структура файлов

Создайте проект в **IntelliJ IDEA** (через `File → New → Project → Spring Initializr` или как пустой Maven-проект). Строго соблюдайте названия пакетов и файлов согласно требованиям ТЗ:

```text
demo2026-app/
├── pom.xml                                        # Зависимости и настройки сборки Maven
└── src/
    └── main/
        ├── java/com/orderapp/
        │   ├── OrderApplication.java              # Главный класс запуска приложения
        │   ├── controller/
        │   │   └── OrderController.java           # Обработка маршрутов и бизнес-логика
        │   ├── entity/
        │   │   └── Order.java                     # JPA-сущность таблицы customer_orders
        │   └── repository/
        │       └── OrderRepository.java           # Интерфейс с SQL-запросами
        └── resources/
            ├── application.properties             # Настройки порта и подключения к PostgreSQL
            └── templates/
                └── index.html                     # HTML-шаблон интерфейса пользователя
```

---

## 4. Шаг 2. Конфигурация Maven (pom.xml)

Файл `pom.xml` управляет библиотеками проекта. Мы подключаем 4 ключевых стартера:
1. **`spring-boot-starter-web`** — запускает встроенный веб-сервер Tomcat и позволяет создавать веб-контроллеры.
2. **`spring-boot-starter-thymeleaf`** — шаблонизатор для вставки Java-переменных прямо в HTML-код.
3. **`spring-boot-starter-data-jpa`** — фреймворк для работы с базой данных и выполнения SQL-запросов.
4. **`postgresql`** — JDBC-драйвер для соединения Java с СУБД PostgreSQL.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://apache.org"
         xmlns:xsi="http://w3.org"
         xsi:schemaLocation="http://apache.org
         http://apache.org">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.orderapp</groupId>
    <artifactId>order-manager</artifactId>
    <version>1.0.0</version>
    <name>order-manager</name>
    <description>Управление заказами</description>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.2.5</version>
        <relativePath/>
    </parent>

    <properties>
        <java.version>17</java.version>
    </properties>

    <dependencies>
        <!-- Веб-сервер и MVC -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <!-- HTML-шаблонизатор Thymeleaf -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-thymeleaf</artifactId>
        </dependency>
        <!-- Работа с БД через JPA -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-data-jpa</artifactId>
        </dependency>
        <!-- Драйвер PostgreSQL -->
        <dependency>
            <groupId>org.postgresql</groupId>
            <artifactId>postgresql</artifactId>
            <scope>runtime</scope>
        </dependency>
        <!-- Автоперезапуск при разработке -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-devtools</artifactId>
            <scope>runtime</scope>
        </dependency>
        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <optional>true</optional>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>
</project>
```

> **Подсказка:** После изменения `pom.xml` нажмите в правом верхнем углу IDE иконку **Load Maven Changes** (синяя буква `m` со стрелками), чтобы зависимости загрузились.

---

## 5. Шаг 3. Подключение к PostgreSQL (application.properties)

В папке `src/main/resources/` откройте файл `application.properties` и укажите параметры вашей базы данных.

```properties
# Имя приложения и порт веб-сервера
spring.application.name=order-manager
server.port=8080

# Параметры подключения к PostgreSQL (замените IP, порт, имя БД, логин и пароль на свои)
spring.datasource.url=jdbc:postgresql://192.168.2.75:5432/demo1
spring.datasource.username=user1
spring.datasource.password=FR3VMU
spring.datasource.driver-class-name=org.postgresql.Driver

# Настройки JPA: none запрещает изменять структуру существующей БД экзамена
spring.jpa.hibernate.ddl-auto=none
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.PostgreSQLDialect

# Отключение кэша Thymeleaf, чтобы правки в index.html применялись сразу после обновления страницы
spring.thymeleaf.cache=false
```
 ---

## 6. Шаг 4. Создание модели данных (Order.java)

Создайте пакет `com.orderapp.entity` и в нём класс `Order`.  
**Зачем это нужно:** Spring Data JPA требует наличия хотя бы одной `@Entity`-сущности, привязанной к таблице базы данных, чтобы инициализировать интерфейс `JpaRepository`.

```java
package com.orderapp.entity;

import jakarta.persistence.*;
import java.time.LocalDate;

/**
 * Сущность, отображающая таблицу заказов customer_orders из базы данных.
 */
@Entity
@Table(name = "customer_orders")
public class Order {

    @Id
    private Long id;

    @Column(name = "order_number")
    private String orderNumber;

    @Column(name = "order_date")
    private LocalDate orderDate;

    @Column(name = "organization_customer_id")
    private Integer customerId;

    @Column(name = "organization_executor_id")
    private Integer executorId;

    // Пустой конструктор обязателен для корректной работы JPA/Hibernate
    public Order() {}

    // Геттеры
    public Long getId() { return id; }
    public String getOrderNumber() { return orderNumber; }
    public LocalDate getOrderDate() { return orderDate; }
    public Integer getCustomerId() { return customerId; }
    public Integer getExecutorId() { return executorId; }

    // Сеттеры
    public void setId(Long id) { this.id = id; }
    public void setOrderNumber(String orderNumber) { this.orderNumber = orderNumber; }
    public void setOrderDate(LocalDate orderDate) { this.orderDate = orderDate; }
    public void setCustomerId(Integer customerId) { this.customerId = customerId; }
    public void setExecutorId(Integer executorId) { this.executorId = executorId; }
}
```

---

## 7. Шаг 5. Слой доступа к данным (OrderRepository.java)

Создайте пакет `com.orderapp.repository` и в нём интерфейс `OrderRepository`.

### Разбор SQL-запроса (важно для защиты работы):
* **Индексы возвращаемого массива `Object[]`:** запрос возвращает 7 столбцов, которые попадают в массив `row`:
  * `row[0]` — `id` заказа
  * `row[1]` — `order_number` (номер заказа)
  * `row[2]` — `order_date` (дата заказа)
  * `row[3]` — `customer_name` (название организации-заказчика)
  * `row[4]` — `city` (адрес/город из таблицы `organizations`)
  * `row[5]` — `phone` (телефон заказчика)
  * `row[6]` — `order_sum` (итоговая сумма заказа)
* **`LEFT JOIN order_items` + `COALESCE(..., 0)`:** гарантирует, что даже если в заказе пока нет товарных позиций, он не пропадёт из списка, а его сумма будет равна `0`.
* **Универсальный поиск (`LIKE`):** функция `LOWER()` приводит и данные из БД, и строку поиска к нижнему регистру, поэтому поиск работает независимо от регистра букв.
* **Динамическая сортировка (`ORDER BY CASE...`):** позволяет безопасно менять поле и направление сортировки внутри одного параметризованного SQL-запроса (защита от SQL-инъекций).

```java
package com.orderapp.repository;

import com.orderapp.entity.Order;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;
import java.util.List;

/**
 * Репозиторий для выполнения запросов к таблицам заказов, организаций и позиций заказа.
 */
public interface OrderRepository extends JpaRepository<Order, Long> {

    @Query(value = """
        SELECT 
            o.id,
            o.order_number,
            o.order_date,
            c.name as customer_name,
            c.address as city,
            c.phone,
            COALESCE(SUM(oi.quantity * oi.price_at_sale), 0) as order_sum
        FROM customer_orders o
        JOIN organizations c ON o.organization_customer_id = c.id
        LEFT JOIN order_items oi ON o.id = oi.customer_order_id
        WHERE (:customer IS NULL OR :customer = '' OR c.name = :customer)
        AND (:search IS NULL OR :search = '' OR 
             LOWER(c.name) LIKE LOWER(CONCAT('%', :search, '%')) OR
             LOWER(c.address) LIKE LOWER(CONCAT('%', :search, '%')) OR
             LOWER(c.phone) LIKE LOWER(CONCAT('%', :search, '%')) OR
             CAST(o.order_date AS TEXT) LIKE CONCAT('%', :search, '%'))
        GROUP BY o.id, o.order_number, o.order_date, c.name, c.address, c.phone
        ORDER BY 
            CASE WHEN :sortField = 'customer_name' AND :sortDir = 'asc' THEN c.name END ASC,
            CASE WHEN :sortField = 'customer_name' AND :sortDir = 'desc' THEN c.name END DESC,
            CASE WHEN :sortField = 'city' AND :sortDir = 'asc' THEN c.address END ASC,
            CASE WHEN :sortField = 'city' AND :sortDir = 'desc' THEN c.address END DESC,
            CASE WHEN :sortField = 'order_sum' AND :sortDir = 'asc' THEN COALESCE(SUM(oi.quantity * oi.price_at_sale), 0) END ASC,
            CASE WHEN :sortField = 'order_sum' AND :sortDir = 'desc' THEN COALESCE(SUM(oi.quantity * oi.price_at_sale), 0) END DESC,
            o.order_date DESC
        """, nativeQuery = true)
    List<Object[]> findOrders(
            @Param("customer") String customer,
            @Param("search") String search,
            @Param("sortField") String sortField,
            @Param("sortDir") String sortDir
    );

    /**
     * Получает уникальный отсортированный список клиентов-покупателей для выпадающего списка.
     */
    @Query(value = "SELECT DISTINCT name FROM organizations WHERE is_buyer = true ORDER BY name", nativeQuery = true)
    List<String> findAllCustomers();
}
```

---

## 8. Шаг 6. Контроллер и обработка ошибок (OrderController.java)

Создайте пакет `com.orderapp.controller` и в нём класс `OrderController`.

### На что обратить внимание:
1. **Сохранение состояния фильтров:** когда пользователь переключает радиокнопку сортировки, выбранный клиент (`customer`) и строка поиска (`search`) не сбрасываются, потому что передаются вместе с формой.
2. **Кодирование кириллицы (`URLEncoder`):** при редиректе в URL русские буквы и пробелы корректно кодируются в UTF-8, чтобы сервер не выдал ошибку `400 Bad Request`.
3. **Безопасный подсчёт суммы:** использование `new BigDecimal(row[6].toString())` защищает от ошибки `ClassCastException`, если драйвер БД вернёт число в формате `Double`, `Long` или `BigDecimal`.
4. **Блок `try-catch`:** перехватывает исключения при работе с базой данных, выводит информацию в консоль для разработчика и передаёт понятное уведомление `errorMessage` пользователю на экран.

```java
package com.orderapp.controller;

import com.orderapp.repository.OrderRepository;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.*;

import java.math.BigDecimal;
import java.net.URLEncoder;
import java.nio.charset.StandardCharsets;
import java.util.Collections;
import java.util.List;

/**
 * Контроллер веб-интерфейса для управления отображением, фильтрацией,
 * поиском и сортировкой заказов.
 */
@Controller
public class OrderController {

    @Autowired
    private OrderRepository orderRepository;

    /**
     * Главная страница приложения. Принимает параметры фильтрации, поиска и сортировки.
     */
    @GetMapping("/")
    public String index(
            @RequestParam(required = false) String customer,
            @RequestParam(required = false) String search,
            @RequestParam(required = false) String sortField,
            @RequestParam(required = false) String sortDir,
            Model model
    ) {
        // Устанавливаем параметры сортировки по умолчанию при первом открытии
        if (sortField == null || sortField.isEmpty()) sortField = "customer_name";
        if (sortDir == null || sortDir.isEmpty()) sortDir = "asc";

        List<Object[]> rows = Collections.emptyList();
        List<String> customers = Collections.emptyList();

        // Обработка исключений: приложение не завершится аварийно при сбое подключения к БД
        try {
            rows = orderRepository.findOrders(customer, search, sortField, sortDir);
            customers = orderRepository.findAllCustomers();
        } catch (Exception e) {
            System.err.println("Ошибка при обращении к базе данных: " + e.getMessage());
            model.addAttribute("errorMessage",
                    "Не удалось загрузить данные из базы данных. Проверьте подключение к серверу PostgreSQL.");
        }

        // Расчёт статистики по текущей выборке
        int totalOrders = rows.size();
        BigDecimal totalSum = BigDecimal.ZERO;
        for (Object[] row : rows) {
            if (row[6] != null) {
                BigDecimal sum = new BigDecimal(row[6].toString());
                totalSum = totalSum.add(sum);
            }
        }

        // Передаём все данные и текущие состояния элементов управления в шаблон index.html
        model.addAttribute("orders", rows);
        model.addAttribute("customers", customers);
        model.addAttribute("selectedCustomer", customer);
        model.addAttribute("searchText", search);
        model.addAttribute("sortField", sortField);
        model.addAttribute("sortDir", sortDir);
        model.addAttribute("totalOrders", totalOrders);
        model.addAttribute("totalSum", totalSum);

        return "index";
    }

    /**
     * Обработка нажатия кнопки «Фильтровать».
     */
    @PostMapping("/filter")
    public String filter(@RequestParam(required = false) String customer) {
        if (customer == null || customer.isEmpty()) {
            return "redirect:/";
        }
        String encoded = URLEncoder.encode(customer, StandardCharsets.UTF_8);
        return "redirect:/?customer=" + encoded;
    }

    /**
     * Обработка нажатия кнопки «Показать все» (сброс фильтров и поиска).
     */
    @PostMapping("/reset")
    public String reset() {
        return "redirect:/";
    }

    /**
     * Обработка нажатия кнопки «Найти».
     */
    @PostMapping("/search")
public String search(@RequestParam(required = false) String searchText) {
if (searchText == null || searchText.isEmpty()) {
return "redirect:/";
}
String encoded = URLEncoder.encode(searchText, StandardCharsets.UTF_8);
return "redirect:/?search=" + encoded;
}
}
```

---

## 9. Шаг 7. Веб-интерфейс и подсветка поиска (index.html)

Создайте файл `index.html` в папке `src/main/resources/templates/`.

### Как реализованы требования ТЗ в шаблоне:
1. **Автоматическая сортировка при клике:** на каждую радиокнопку добавлено событие `onchange="this.form.submit()"`. Как только пользователь переключает поле или направление сортировки, форма сразу отправляется на сервер.
2. **Сохранение контекста:** скрытые поля `<input type="hidden" name="customer" ...>` и `<input type="hidden" name="search" ...>` внутри формы сортировки позволяют сортировать уже отфильтрованный список заказов.
3. **Подсветка ячеек цветом при поиске:** используется встроенная утилита Thymeleaf `#strings.containsIgnoreCase(значение, searchText)`. Если ячейка содержит искомый текст, ей автоматически присваивается CSS-класс `.highlight` (ярко-жёлтый фон).
4. **Обратная связь с пользователем:** если возникла ошибка БД (`errorMessage`), сверху выводится красный предупреждающий блок; если по фильтру ничего не найдено — в таблице отображается строка *«Нет данных»*.


```html

<!DOCTYPE html>
<html lang="ru" xmlns:th="http://thymeleaf.org">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Заказы — Управление заказами</title>
    <style>
        * {
            box-sizing: border-box;
            font-family: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;
        }
        body {
            background-color: #f4f6f9;
            margin: 0;
            padding: 24px;
            color: #222;
        }
        .container {
            max-width: 1150px;
            margin: 0 auto;
            background: #ffffff;
            padding: 24px 30px;
            border-radius: 8px;
            box-shadow: 0 2px 10px rgba(0, 0, 0, 0.08);
        }
        h2 {
            margin-top: 0;
            margin-bottom: 20px;
            color: #1f2d3d;
            border-bottom: 2px solid #e9ecef;
            padding-bottom: 10px;
        }
        .error-banner {
            background-color: #f8d7da;
            color: #842029;
            border: 1px solid #f5c2c7;
            padding: 12px 16px;
            border-radius: 6px;
            margin-bottom: 18px;
            font-weight: 500;
        }
        .controls-panel {
            display: flex;
            flex-wrap: wrap;
            gap: 20px;
            background-color: #f8f9fa;
            padding: 16px;
            border-radius: 6px;
            border: 1px solid #dee2e6;
            margin-bottom: 20px;
            align-items: center;
        }
        .control-group {
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            gap: 10px;
        }
        .control-group strong {
            margin-right: 4px;
            color: #333;
        }
        .radio-label {
            display: inline-flex;
            align-items: center;
            gap: 4px;
            cursor: pointer;
            background: #fff;
            padding: 5px 10px;
            border: 1px solid #ced4da;
            border-radius: 4px;
            font-size: 14px;
        }
        .radio-label:hover {
            background-color: #eef2f7;
        }
        .divider {
            width: 1px;
            height: 28px;
            background-color: #ced4da;
        }
        select, input[type="text"] {
            padding: 7px 12px;
            border: 1px solid #ced4da;
            border-radius: 4px;
            font-size: 14px;
            min-width: 220px;
        }
        button {
            padding: 7px 15px;
            border: none;
            border-radius: 4px;
            font-size: 14px;
            cursor: pointer;
            font-weight: 500;
            transition: background-color 0.2s;
        }
        .btn-primary {
            background-color: #0d6efd;
            color: #fff;
        }
        .btn-primary:hover {
            background-color: #0b5ed7;
        }
        .btn-secondary {
            background-color: #6c757d;
            color: #fff;
        }
        .btn-secondary:hover {
            background-color: #5c636a;
        }
        .btn-success {
            background-color: #198754;
            color: #fff;
        }
        .btn-success:hover {
            background-color: #157347;
        }
        table {
            width: 100%;
            border-collapse: collapse;
            margin-bottom: 18px;
            font-size: 14px;
        }
        th, td {
            border: 1px solid #dee2e6;
            padding: 10px 12px;
            text-align: left;
        }
        th {
            background-color: #e9ecef;
            font-weight: 600;
            color: #212529;
        }
        tr:nth-child(even) {
            background-color: #fcfcfd;
        }
        tr:hover {
            background-color: #f1f5f9;
        }
        .empty-row {
            text-align: center;
            color: #6c757d;
            font-style: italic;
            padding: 20px;
        }
        .highlight {
            background-color: #fff3cd !important;
            font-weight: 600;
            color: #664d03;
        }
        .stats-bar {
            display: flex;
            gap: 30px;
            background-color: #eef4ff;
            border: 1px solid #cfe2ff;
            padding: 12px 18px;
            border-radius: 6px;
            font-size: 15px;
            color: #084298;
        }
    </style>
</head>
<body>

<div class="container">
    <h2>Работа с заказами</h2>

    <!-- Вывод сообщения об ошибке, если БД недоступна -->
    <div th:if="${errorMessage != null}" class="error-banner" th:text="${errorMessage}"></div>

    <!-- Блок 1: Сортировка (срабатывает автоматически при переключении радиокнопок) -->
    <div class="controls-panel">
        <form th:action="@{/}" method="get" class="control-group">
            <!-- Сохраняем текущие фильтр и поиск при переключении сортировки -->
            <input type="hidden" name="customer" th:if="${selectedCustomer != null}" th:value="${selectedCustomer}">
            <input type="hidden" name="search" th:if="${searchText != null}" th:value="${searchText}">

            <strong>Сортировать по:</strong>
            <label class="radio-label">
                <input type="radio" name="sortField" value="customer_name"
                       th:checked="${sortField == 'customer_name'}"
                       onchange="this.form.submit()"> Заказчик
            </label>
            <label class="radio-label">
                <input type="radio" name="sortField" value="city"
                       th:checked="${sortField == 'city'}"
                       onchange="this.form.submit()"> Город
            </label>
            <label class="radio-label">
                <input type="radio" name="sortField" value="order_sum"
                       th:checked="${sortField == 'order_sum'}"
                       onchange="this.form.submit()"> Сумма
            </label>

            <div class="divider"></div>

            <label class="radio-label">
                <input type="radio" name="sortDir" value="asc"
                       th:checked="${sortDir == 'asc'}"
                       onchange="this.form.submit()"> По возрастанию
            </label>
            <label class="radio-label">
                <input type="radio" name="sortDir" value="desc"
                       th:checked="${sortDir == 'desc'}"
                       onchange="this.form.submit()"> По убыванию
            </label>
        </form>
    </div>

    <!-- Блок 2: Фильтрация по клиенту и Поиск -->
    <div class="controls-panel" style="justify-content: space-between;">
        <!-- Фильтр по клиенту -->
        <div class="control-group">
            <form th:action="@{/filter}" method="post" class="control-group">
                <select name="customer">
                    <option value="">Все заказчики</option>
                    <option th:each="cust : ${customers}"
                            th:value="${cust}"
                            th:text="${cust}"
                            th:selected="${cust == selectedCustomer}">
                    </option>
                </select>
                <button type="submit" class="btn-primary">Фильтровать</button>
            </form>

            <form th:action="@{/reset}" method="post">
                <button type="submit" class="btn-secondary">Показать все</button>
            </form>
        </div>

        <!-- Поиск с подсветкой ячеек -->
        <form th:action="@{/search}" method="post" class="control-group">
            <input type="text" name="searchText" placeholder="Введите текст для поиска..."
                   th:value="${searchText}">
            <button type="submit" class="btn-success">Найти</button>
        </form>
    </div>

    <!-- Блок 3: Таблица заказов -->
    <table>
        <thead>
        <tr>
            <th>Заказчик</th>
            <th>Город</th>
            <th>Телефон</th>
            <th>Дата</th>
            <th>Сумма</th>
        </tr>
        </thead>
        <tbody>
        <!-- Если список пуст -->
        <tr th:if="${#lists.isEmpty(orders)}">
            <td colspan="5" class="empty-row">Нет данных</td>
        </tr>

        <!-- Перебор строк результата SQL-запроса:
             row[2] = order_date, row[3] = customer_name, row[4] = city, row[5] = phone, row[6] = order_sum -->
        <tr th:each="row : ${orders}">
            <!-- Заказчик -->
            <td th:text="${row[3]}"
                th:classappend="${searchText != null and !searchText.isEmpty() and row[3] != null and #strings.containsIgnoreCase(row[3].toString(), searchText)} ? 'highlight' : ''">
            </td>

            <!-- Город -->
            <td th:text="${row[4]}"
                th:classappend="${searchText != null and !searchText.isEmpty() and row[4] != null and #strings.containsIgnoreCase(row[4].toString(), searchText)} ? 'highlight' : ''">
            </td>

            <!-- Телефон -->
            <td th:text="${row[5]}"
                th:classappend="${searchText != null and !searchText.isEmpty() and row[5] != null and #strings.containsIgnoreCase(row[5].toString(), searchText)} ? 'highlight' : ''">
            </td>

            <!-- Дата -->
            <td th:text="${row[2]}"
                th:classappend="${searchText != null and !searchText.isEmpty() and row[2] != null and #strings.containsIgnoreCase(row[2].toString(), searchText)} ? 'highlight' : ''">
            </td>

            <!-- Сумма -->
            <td th:text="${row[6]}"></td>
        </tr>
        </tbody>
    </table>

    <!-- Блок 4: Статистика по текущей выборке -->
    <div class="stats-bar">
        <div><strong>Всего заказов: <span th:text="${totalOrders}">0</span></strong></div>
        <div><strong>Общая сумма: <span th:text="${totalSum}">0</span></strong></div>
    </div>
</div>

</body>
</html>
```
---

## 10. Шаг 8. Точка входа и запуск (OrderApplication.java)

В корневом пакете `com.orderapp` создайте главный класс приложения, который запускает встроенный веб-сервер и контекст Spring Boot:

```java
package com.orderapp;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

/**
 * Главный класс запуска Spring Boot приложения «Управление заказами».
 */
@SpringBootApplication
public class OrderApplication {
    public static void main(String[] args) {
        SpringApplication.run(OrderApplication.class, args);
        System.out.println("""        
        Программа запущена!
        Доступно по адресу: http://localhost:8080 """);
    }
}
```

### Инструкция по запуску:
1. Откройте файл `OrderApplication.java` и нажмите зелёную кнопку **Run (`Shift + F10`)** напротив метода `main`.
2. Дождитесь появления в консоли сообщения: `Программа запущена! Доступно по адресу: http://localhost:8080`.
3. Откройте браузер и перейдите по адресу **`http://localhost:8080`**.

---

## 11. Отладка и проверка перед сдачей

Для подтверждения выполнения требования ТЗ **«Использовать отладку и обработку исключительных ситуаций»** выполните следующие шаги:

1. **Проверка в режиме отладчика (Debugger):**
   * Откройте `OrderController.java` и кликните слева от номера строки `int totalOrders = rows.size();` (появится красный кружок — точка останова / Breakpoint).
   * Запустите проект в режиме отладки — **Debug (`Shift + F9`)**.
   * Обновите страницу в браузере: выполнение остановится на выбранной строке, и во вкладке **Variables** внизу IDE вы сможете проинспектировать содержимое списка `rows` и значения параметров `sortField`, `customer`, `search`.
2. **Проверка обработки исключений (`try-catch`):**
   * Временно измените пароль в `application.properties` на неверный и перезапустите проект.
   * При открытии `http://localhost:8080` приложение не завершится аварийно с системной ошибкой `Whitelabel Error Page`, а выведет пользователю аккуратное предупреждение и отобразит `Всего заказов: 0`.
   * Верните правильный пароль в `application.properties`.
3. **Финальный чек-лист перед сдачей эксперту:**
   * [x] Радиокнопки сортировки перестраивают таблицу сразу после переключения.
   * [x] Кнопка **«Фильтровать»** оставляет заказы выбранного клиента, а **«Показать все»** возвращает полный список.
   * [x] Кнопка **«Найти»** отбирает подходящие строки и подсвечивает жёлтым цветом ячейки с совпадениями.
   * [x] Поля **«Всего заказов»** и **«Общая сумма»** корректно пересчитываются при любом фильтре или поиске.
   * [x] Код оформлен с комментариями на русском языке, структура пакетов и имя приложения (`order-manager`) соответствуют заданию.

