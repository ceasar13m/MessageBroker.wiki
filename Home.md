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


