##### Данные требования обязательны для успешной сдачи задач, а так же
https://drive.google.com/file/d/0B4SRlKEfyfEaYzZxX0RPYnRZY0U/view

#### Repository & project structure
* Сдача задачи осуществляется в ветке `<github-login>/taskXX/root`
* Предварительный аудит кода по запросу в ветке `<github-login>/taskXX/audit`
* Реализация задачи располагается в пакете `org.csc.nsk.java2017.impl.<github-login>.taskXX`
* Каждый коммит должен содержать префикс `taskXX: `. После чего, короткое, максимально приближенное к реальности описание того, ради чего были сделаны все эти изменения.

#### Наши Best Practices
* Не допускается использование синглтонов и любых других разновидностей глобальных данных.
* Не допускается использование `instanceof` и аналогичных рефлективных подходов для принятия решений на основе динамического типа объектов. Если вам нужно принимать решения на основе динамического типа - используйте виртуальный полиморфизм. Исключение применимое к нашим реалиям - метод equals, для определения совпадения типа.
* Если область видимости класса/метода/переменной можно сузить, ее следует сузить.
* Все классы в программе должны быть abstract либо final.
* При наследовании от класса, допускается override исключительно абстрактных методов.
* Наследование допускается *исключительно* в 3х вариантах
    * интерфейс может extends другие интерфейсы
    * final/abstract class может extends abstract class
    * final/abstract class  может implements интерфейсы
* Не допускается использование `break label` & `continue label`
* Использование synchronized методов допускается только для внутренних/вложенных классов экземпляры которых никогда не покидают тело объемлющего класса (и в общем случае не рекомендуется вовсе). Сихронизация должна обеспечиваться с помощью synchronized блоков и использовать выделенный lock-объект.

#### Copyright
В начале каждого файла должен располагаться копирайт следующего формата:
```
/*
 * Task XX - Task Name
 * CSC Nsk Java 2017
 * Created by <username> on 2017/10/2
 */
```
Ропозиторий содержит необходимые файлы конфигурация для idea, нужно только убедится что она их не перезаписала после импорта проекта (ресетнуть через гит, если удалены).

#### Code Style
* Будет поправлен чекстайлом ...
* ... а где не будет, мы дополним по необходимости.

* Не должно быть закоментированного кода. (Комментарии - ок, не ок, код закрытый комментариями "про запас", или "для отладки". Для отладки используйте отладчик, или логирование. "Про запас" - помнит система контроля версий.)

#### Структура Java файла

```
// Copyright Notice

package thingamajig.io;

import thingamajig.utils;

import static thingamajig.utils.Bass;

public class Buffer {
  public static final String SOME_CONSTANT = "123";
  
  public static class NestedBuffer {
  }
  
  public class InnerBuffer {
  }

  public static void staticFoo() {
  }

  // public static "constructors" a.k.a 'factory method'
  public static Buffer makeBufferWithStuff(Stuff f) {
  }

  // instance-variables (TODO: need to define order for visibility modifiers)
  private int mCounter = 0;
  private String mString = "";

  // Actual constructors
  public Buffer() {
  }

  // public and private instance methods grouped logically according to their shared responsibilities & data
  public void doBuffering() {
  }

  private void doInputBuffering() {
  }

  private void doOutputBuffering() {
  }

  // public non-internally used getter methods and 'obvious' overrides

  private static final String SOME_PRIVATE_CONSTANT = "123";

  private static void privateStaticFoo() {
  }
  
  private static class PrivateNestedBuffer {
  }
  
  private class PrivateInnerBuffer {
  }
}
```

- приватные инстанс методы располагаются по месту использования, в попытке отразить логическую структуру алгоритма/структуры данных
- тривиальные геттры рекомендуется располагать непосредственно перед началом статической приватной части класса, после всех прочих инстанс членов