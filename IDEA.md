### [Top 15 IntelliJ IDEA shortcuts, 8 min](https://www.youtube.com/watch?v=QYO5_riePOQ)

### <a href="http://jeeconf.com/archive/jeeconf-2013/materials/intellij-idea/">Эффективная работа с кодом в IntelliJ IDEA</a>

### <a href="https://www.youtube.com/watch?v=eq3KiAH4IBI">42 IntelliJ IDEA Tips and Tricks</a>

### <a href="https://blog.jetbrains.com/idea/2016/12/ide-features-trainer/">IDEA Features Trainer</a>

### <a href="http://info.javarush.ru/idea_help/2014/01/22/Руководство-пользователя-IntelliJ-IDEA-Отладчик-.html">Отладчик IntelliJ IDEA</a>

### <a href="https://www.mkyong.com/intellij/intellij-idea-run-debug-web-application-on-tomcat/">IntelliJ IDEA – Run / debug web application on Tomcat</a>

### [Advanced Breakpoint Settings in IDEA](https://nirlaor.wordpress.com/2011/02/10/advanced-breakpoint-settings-in-idea/)

### <a href="https://habrahabr.ru/post/279897/">Настройка Jetbrains IntelliJ Idea в Linux Ubuntu 14.04 LTS</a>

### [Intellij Jvm Options Explained](https://github.com/FoxxMD/intellij-jvm-options-explained)

### <a href="http://stackoverflow.com/questions/8942751/use-intellij-to-generate-class-diagram#26926334">Generate class diagram</a>

### <a href="http://stackoverflow.com/a/40556256/548473">Debug JSP</a>

### [Сравнение файлов и папок в IntelliJ IDEA](https://habr.com/ru/post/491496/)

### [Лучшие плагины IntelliJ IDEA](https://habr.com/ru/post/486578/)

Справочник (поиск) по использованию горячих клавиш: `Ctrl+Shift+A`

## <a name="download">Скачивание IDEA и плагинов из РФ</a>
- Работать на новой [IntelliJ IDEA Early Access Program](https://www.jetbrains.com/idea/nextversion/)
- IDEA: ссылку вида https://download.jetbrains.com/idea/ideaIU-2024.2.1.exe меняете на https://download-cdn.jetbrains.com/idea/ideaIU-2024.2.1.exe 
- Plugins: 
  - находите плагин на сайте jetbrains, например https://plugins.jetbrains.com/plugin/9525--env-files-support
  - переходите на вкладку versions, жмете download
  - переходите по ссылке вида https://plugins.jetbrains.com/files/9525/589325/idea-php-dotenv-plugin-2024.2.1.zip?updateId=589325&pluginId=9525&family=INTELLIJ , получаете ошибку 451
  - [включаете VPN](https://github.com/JavaOPs/topjava/wiki/VPN) или меняете в урле plugins.jetbrains.com на downloads.marketplace.jetbrains.com, ссылка становится такой: https://downloads.marketplace.jetbrains.com/files/24765/598669/ide-workspace-242.22650.zip?updateId=598669&pluginId=24765&family=INTELLIJ
  - скачиваете архив. В идее в раздеел plugins жмете шестеренку, там [Install Plugin from disk](https://www.jetbrains.com/help/idea/managing-plugins.html#install_plugin_from_disk).

## <a name="not_work">Если приложение работает, а IDEA отказывается и причина непонятна</a>
- Maven -> первая кнопка: `Reload All Maven Projects`. 
- Maven clean package
- `File -> Invalidate Caches/Restart -> Поднять первые 2 галочки -> Invalidate and Restart`

![image](https://user-images.githubusercontent.com/13649199/115931998-c7da0000-a494-11eb-87bc-11be22d15e27.png)

- Удалить `.idea` и `*.iml` и сделать проект заново

<h2 name="utf8-console">Выставить кодировку UTF-8 в консоли</h2>

- `Help menu -> Edit Custom VM Options`: добавьте
```
 -Dfile.encoding=UTF-8
 -Dconsole.encoding=UTF-8
```
Также для IDEA возможно поможет [откат на JDK-17](https://javarush.com/groups/posts/1077-problema-s-kodirovkoy-v-intellij-idea)

- Restart IntelliJ

<h2 name="settings">Советы по настройка остальных опций</h2>

- [Slow startup time on Windows](https://youtrack.jetbrains.com/issue/IDEA-211178#focus=streamItem-27-3412218.0-0)
- [Customize IntelliJ IDEA Memory](http://tomaszdziurko.com/2015/11/1-and-the-only-one-to-customize-intellij-idea-memory-settings)
- [Increase IDE memory limit in IntelliJ IDEA](https://stackoverflow.com/questions/13578062)
- [Configure the terminal emulator](https://www.jetbrains.com/help/idea/terminal-emulator.html#configure-the-terminal-emulator)

## Показывать строчки в IDEA:
![image](https://cloud.githubusercontent.com/assets/13649199/18053369/b39438d6-6e07-11e6-8a74-dbf796ecb5d5.png)

<h2 name="maven_update">Обновить зависимости в maven проекте:</h2>

![image](https://cloud.githubusercontent.com/assets/13649199/18507767/6b20f57e-7a7a-11e6-9f0c-8b175c152ff5.png)

<h2 name="deploy_war">Деплой war в Tomcat (`Application Context` должен быть тот же, что и url приложения, деплоить надо `war exploded`)</h2>

![tomcat](https://cloud.githubusercontent.com/assets/975870/11599106/057932c4-9ad6-11e5-9e9e-fe9fd389532e.png)

## Remote debug в новой IDEA:
Порт remote debug по умолчаниню у Tomcat: 8000
![Remote debug](https://user-images.githubusercontent.com/13649199/59295289-fc22e980-8c8b-11e9-8720-967e1684185e.png)

##   Ошибки Spring: There is more than one bean / Coudln't autowire:
![spring_ctx](https://cloud.githubusercontent.com/assets/13649199/10559681/96b8bcca-74ff-11e5-8203-8d0d4cf1bd19.png)

### Проверьте, что правильно выставлены профили Spring.

![image](https://cloud.githubusercontent.com/assets/13649199/25596554/58158758-2ed2-11e7-9d42-71501a700deb.png)

### Для тестовых контекстов поставьте чекбокс Check test files в Inspections.

![image](https://cloud.githubusercontent.com/assets/13649199/18831817/8a858f22-83f0-11e6-837e-bf5317b33b3a.png)

### Проверьте - нет ли лишних бинов (или наоборот их не хватает) в Project Structure->Modules->Spring (если не работает редактирование- удалить и создать заново):

![image](https://cloud.githubusercontent.com/assets/13649199/22221277/52c03cb4-e1c3-11e6-9039-08787e31a505.png)

-------------------------

## Поставить кодировку UTF-8

Выставьте в `Settings->File Encoding` везде UTF-8.

По умолчанию: `File-> Other Settings-> Default Settings..->File Encoding`

Также можно сконвертировать файл в нужную кодировку внизу в строке статуса (View -> Status Bar поднят).
![utf-8](https://cloud.githubusercontent.com/assets/13649199/10559841/e1b65654-7501-11e5-8913-d2b5b4e25087.png)

-------------------------

<h2 name="cache">Запускать браузер с чистым кэшем в инкогнито</h2>

[Open browser in Incongnito mode](https://stackoverflow.com/questions/38243972/548473)

`Settings... (Ctrl+Alt+S) -> Tools -> Web Browsers`

- Default browser: First listed
- Edit -> Command line options: `-incognito`

![image](https://user-images.githubusercontent.com/13649199/128266892-581be158-a934-480a-89f1-fe6b9df07285.png)

---------------

## Поменять фонт по умолчанию (DejaVu) или **[новый JetBrains Mono](https://habr.com/ru/company/jugru/news/t/484134/)**:

- Скачиваете [DejaVu](https://sourceforge.net/projects/dejavu) или [JetBrainsMono](https://www.jetbrains.com/lp/mono) и устанавливаете в операционную систему (<a href="http://netler.ru/ikt/windows7-font.htm">установка в Windows</a>)
- Перегружаете IDEA
- В IDEA Settings нужно сделать схеме Save As с именем, отличным от Default:
![idea_fonts](https://cloud.githubusercontent.com/assets/11200258/11875035/b09d058c-a4f3-11e5-9d35-88e1b607c310.png)

<hr>

## Добавить поддержку DB в JDBC
- сконфигурить DataSource
- проверить включенный плагин `Database Tools and SQL` и `IntelliLang`
- `Alt+Enter` на SQL и кликнуть на: 
   - выбрать `Language Injection Settings`
![image](https://user-images.githubusercontent.com/13649199/75113155-3f778980-565c-11ea-8094-1bd9a28d05c3.png)
   - выбрать `PostgreSQL`
![image](https://user-images.githubusercontent.com/13649199/75113178-70f05500-565c-11ea-8e84-9b524e41f29c.png)

<h2 name="jpa">Добавить JPA:</h2>

![image](https://user-images.githubusercontent.com/13649199/109398953-e4ecc980-7950-11eb-94d2-82fa8e43169d.png)

![image](https://user-images.githubusercontent.com/13649199/109398965-f46c1280-7950-11eb-8433-0ccede43267a.png)

![image](https://cloud.githubusercontent.com/assets/13649199/16520135/b87ba914-3f96-11e6-8758-4ebd45443165.png)

<h2 name="update_runtime">Для динамической перегрузки ресурсов кнопка нажмите кнопку `Update Resource on Frame Deactivation`</h2>

![image](https://user-images.githubusercontent.com/13649199/216185863-ed535918-79f4-4738-9f82-8c0c075abf4b.png)

## В spring-db.xml неактивные профили не становяться серыми

Проверьте
![image](https://cloud.githubusercontent.com/assets/13649199/22104238/562485bc-de4f-11e6-9efb-dc2f5e4132c6.png)

## Если непонятно, что за класс или метод перед вами:
Посмотреть javadoc: `Ctrl+N`:`имя_класса`
Если нет исходников - попробовать загрузить через Maven (если не получается- можно попробовать вручную с [Maven Central](http://search.maven.org/#browse))

![image](https://user-images.githubusercontent.com/13649199/37712797-0975ddf2-2d26-11e8-9ef0-4e7132b84d8f.png)

Читать javadoc можно напрямую, либо через `Ctrl+Q`

<h2 name="commit">Move Changes tab inside Git</h2>

![image](https://github.com/JavaOPs/topjava/assets/13649199/0d78bb1d-f730-4799-8bce-2c62822021cd)

<h2 name="licence">JetBrains Ultimate Trial действует 30 дней</h2>


JetBrains ушла из РФ (<a href="#download">cкачивание IDEA и плагинов из РФ</a>). Поле окончании триала можно:
- Поставить [GigaIDE от СБЕРа](https://habr.com/ru/companies/haulmont/articles/828828/)
- Обновить версию (если устарела) и снова выбрать в окне активации снова триал
- [Переустановить Trial](https://www.youtube.com/watch?v=sW7uO_8OatE&) или [бесплатная активация](https://www.youtube.com/watch?v=Xr3h2VHRtFY)
- Создать новый gmail, войти под ним в JetBrains, запросить trial для нового аккаунта
- Устанавливать на 30 дней по [программе раннего доступа EAP](https://www.jetbrains.com/ru-ru/resources/eap/)
- Найти объявления на Авито об активации студенческой лицензии
- Купить или попросить у знакомых [школьную или студенческую почту (**не РФ**)](https://www.jetbrains.com/ru-ru/community/education/#students). Cсылки [по этим вариантам](https://javarush.ru/groups/posts/2110-intellij-idea-gayd-po-polucheniju-ultimate-versii-za-kopeyki). Сделать [заявку на получения ключа](https://www.jetbrains.com/shop/eform/students), на эту почту придет письмо с ссылкой для подтверждения, затем письмо с ключем на 1 год.
- [Купить](https://www.jetbrains.com/ru-ru/idea/buy/#personal?billing=monthly), ссылка [для РФ](https://www.syssoft.ru/JetBrains/JetBrains-IntelliJ-IDEA/)
- Кряки (https://t.me/JavaOPs/20184 и ниже), [rutracker IDEA Ultimate 2024.2.3](https://rutracker.org/forum/viewtopic.php?t=6577904)
- Не работает:
  - [За решение задач на Stepik](https://support.stepik.org/hc/ru/articles/360010105180-Как-получить-лицензионный-ключ-от-JetBrains-) (можно не выходя из IDEA через [EduTools плагин](http://javaops.ru/view/story/story21#edutools)) лицензий с января 2023г не выдают.
