# Рассуждения по теме

## Реализация pub/sub.
Будет интерфейс 
```java
public interface Observed {
    void addObserver(Observer observer);
    void removeObserver(Observer observer);
    void notifyObservers();
}
```

Его реализациями будут конкретные "Публицисты". Классы, которые имплементят будут иметь хранилище своих подписчиков: (List/ HashMap/ ArrayList). Методы нужны, соответственно, для добавления, удаления и перебирания подписчиков.

Так же будет интерфейс
```java
public interface Observer {
    void handleEvent(int temp, int presser);
}
```

От него будут имплементить подписчики

Более подходящий вариант для нашего проекта: 

## Pattern Mediator

Википедия пишет: 
Посредник (англ. Mediator) — поведенческий шаблон проектирования, обеспечивающий взаимодействие множества объектов, формируя при этом слабую связанность и избавляя объекты от необходимости явно ссылаться друг на друга.

Я не стал вникать в глубины паттерна, но для себя взял такой вариант:

Есть интерфейс: 
```java
public interface Mediator {
    void handleEvent(int temp, int presser);
}
```


Есть интерфейс: 
```java
public interface Client {
    void handleEvent(int temp, int presser);
}
```