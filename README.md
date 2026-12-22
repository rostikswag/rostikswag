<p align="center">
  <img src="assets/header.svg" width="100%" alt="rostikswag · Android, Java, XML и JUnit" />
</p>

## QuizMaster · Викторина для Android

Узнаешь кота в капюшоне? А сможешь перевести 101 из двоичной системы в десятичную? В **Quiz** я собрал 20 вопросов о мемах и информатике. Играть можно без интернета на русском и английском языках.

<p align="center">
  <a href="https://github.com/rostikswag/QuizMaster"><img width="140" src="assets/code.svg" alt="Исходный код QuizMaster" /></a>
  &nbsp;
  <a href="https://github.com/rostikswag/QuizMaster/blob/main/downloads/Quiz.apk?raw=true"><img width="140" src="assets/apk.svg" alt="Скачать Quiz.apk для Android" /></a>
</p>

<p align="center">
  <img width="26%" src="https://raw.githubusercontent.com/rostikswag/QuizMaster/main/docs/darksettings.png" alt="Тёмная тема и смена языка" />
  &nbsp;
  <img width="26%" src="https://raw.githubusercontent.com/rostikswag/QuizMaster/main/docs/meme.png" alt="Вопрос про кота в капюшоне" />
  &nbsp;
  <img width="26%" src="https://raw.githubusercontent.com/rostikswag/QuizMaster/main/docs/scoreB.png" alt="Результат и личный рекорд" />
</p>

<details>
<summary><strong>Почему двойное нажатие даёт только один балл?</strong></summary>

Правила викторины я вынес в [QuizGame.java](https://github.com/rostikswag/QuizMaster/blob/main/app/src/main/java/ru/study/quiz/QuizGame.java#L21-L26). После первого нажатия игра запоминает выбранный вариант и игнорирует повторные нажатия до следующего вопроса.

В [тесте на JUnit](https://github.com/rostikswag/QuizMaster/blob/main/app/src/test/java/ru/study/quiz/QuizGameTest.java#L15-L19) я дважды отправляю правильный ответ и проверяю, что счёт равен единице. Этот тест можно запустить без эмулятора.

</details>
