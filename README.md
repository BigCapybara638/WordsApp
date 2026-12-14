# WordsApp

Личный словарь для Android. Пользователь добавляет слова с переводом, объединяет их в категории и выбирает, какие темы включить в тренировку. Набор на один проход ограничен **20 разными карточками**.

## Как выбираются слова

1. [DbHelper.kt](app/src/main/java/com/example/wordsapp/db/DbHelper.kt) читает слова из отмеченных категорий. Данные хранятся в двух таблицах SQLite — `words` и `category`.
2. [LearningFragment.kt](app/src/main/java/com/example/wordsapp/ui/learning/LearningFragment.kt) даёт каждой карточке вес `11 − indexLearning`, перемешивает список, убирает повторы по ID и берёт первые 20 слов.
3. Ответ «знаю» уменьшает индекс на единицу, «не знаю» увеличивает. Границы индекса — от 1 до 10.

Например, при индексе 2 в список до перемешивания попадут 9 копий слова, при индексе 8 — 3 копии. В итоговой тренировке каждое слово встречается максимум один раз. Текущая формула даёт больший вес карточкам с **меньшим** индексом.

## Как проверить

Выберите две категории, в которых вместе больше 20 слов. Пройдите тренировку и проверьте, что карточки не повторяются. Снимите отметку с одной категории и начните заново. Учёт серии занятий вынесен в [StreakManager.kt](app/src/main/java/com/example/wordsapp/StreakManager.kt), виджет — в [MyAppWidgetProvider.kt](app/src/main/java/com/example/wordsapp/MyAppWidgetProvider.kt).

## Запуск на Android

Откройте корень проекта в Android Studio с JDK 17 и Android SDK 36. Выберите модуль `app` и устройство с Android 7.0 (API 24) или новее. [Конфигурация сборки](app/build.gradle.kts).

Сборка debug APK из корня проекта в Windows:

```powershell
.\gradlew.bat :app:assembleDebug
```

В macOS и Linux используйте `sh gradlew :app:assembleDebug`.
