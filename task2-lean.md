# Задание 2. Продвинутый уровень: сложные иерархии, полиморфизм и UML

## Образовательная платформа (`Course`, `VideoCourse`, `TextCourse`)

**История:** Платформа онлайн-обучения предлагает видеолекции и текстовые уроки. Прогресс считается по-разному: для видео — по времени, для текста — по прочитанным страницам.

---

## Задание

Создайте базовый класс `Course` и дочерние `VideoCourse` и `TextCourse`. Переопределите метод `update_progress(value)`.



---

## Архитектура решения (шаги)

1. Создайте `Course` с `_title`, `_progress` (в %).
2. В `VideoCourse` `update_progress(minutes)` пересчитывает минуты в проценты от общей длины.
3. В `TextCourse` `update_progress(pages)` пересчитывает страницы в проценты.
4. Обновите прогресс прохождения курсов.
5. Постройте UML-диаграмму.

**Подсказка:** Храните общий объём (`_total_minutes` или `_total_pages`) в дочерних классах.

---

## Ожидаемый результат

Пример результата (вывод в консоль):

```text
Видеокурс: просмотрено 30 мин. Прогресс: 50%
Текстовый курс: прочитано 10 стр. Прогресс: 20%
```

---

## UML-диаграмма классов


```mermaid
classDiagram
    class Course {
        -_title: str
        -_progress: int
        +update_progress(value)
        +show_progress()
    }

    class VideoCourse {
        -_total_minutes: int
        +update_progress(minutes)
    }

    class TextCourse {
        -_total_pages: int
        +update_progress(pages)
    }

    Course <|-- VideoCourse : наследование
    Course <|-- TextCourse : наследование
```
