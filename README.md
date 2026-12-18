<p align="center"><img src="src/main/resources/assets/easyplacefix/icon.png" width="96" alt="Ступенька со знаком места установки"></p>

# EasyPlaceFix

Ступенька должна смотреть туда, куда смотрит на схеме. EasyPlaceFix дополняет Litematica: помогает поставить направленные блоки по схеме и собрать нужные материалы. Это клиентский аддон, а не самостоятельная Litematica.

**Minecraft 26.4 · Fabric · Java 25 · Client**

[Быстрый старт](#быстрый-старт) · [Руководство](docs/USER_GUIDE_RU.md) · [English guide](docs/USER_GUIDE_EN.md) · [Изменения](CHANGELOG.md)

![Схема PhotoCraft: одна и та же ступенька, повернутая не туда и совмещенная со схемой](docs/media/01-orientation.png)

*Иллюстрация поворота блока, не скриншот игры.*

## Быстрый старт

1. Поставь Fabric Loader **0.20.1+**, [Fabric API](https://modrinth.com/mod/fabric-api) **0.169.3+26.4**, [Litematica](https://modrinth.com/mod/litematica) **0.30.0** и [MaLiLib](https://modrinth.com/mod/malilib) **0.31.0** для **Minecraft 26.4**. Игровой JAR аддона положи в папку mods.
2. Сперва проверь в одиночном мире на своей схеме. В настройках Litematica открой вкладку **Easy Fix** и включи **EasyPlaceFix**. Он выключен по умолчанию. В Litematica отдельно включи режим **Easy Place**.
3. Если блок стоит не той стороной, включи **Диагностические сообщения**. Укажи блок, версии Minecraft и трех модов, приложи вывод **/easyplacefix report** и шаги, на которых это видно в одиночной игре.

![Фрагмент штатной вкладки Easy Fix в окне настроек Litematica 0.30.0](docs/media/03-native-easy-fix.png)

*Кадр тестового клиента Minecraft 26.4. Показано начало списка настроек Litematica; это не отдельное окно мода.*

**Серверы.** Пользуйся Easy Place только там, где правила это разрешают. Поддержка DonutSMP не заявлена. Если Easy Place запрещен, оставь схему визуальной подсказкой и строй вручную.

## Что собрать перед стройкой

**/easyplacefix materials** показывает сводку, **/easyplacefix materials missing** оставляет только недостающие позиции. Экспорт сохраняется в **easyplacefix/materials/** игрового профиля и доступен в XLSX, CSV, Markdown и JSON.

![Схема PhotoCraft: список Litematica становится сводкой недостающих материалов и файлом для подготовки](docs/media/02-materials.png)

*Иллюстрация, не скриншот. Содержимое примера вымышленное.*

## Сборки и совместимость

| Сборка | Minecraft | Где взять |
| --- | --- | --- |
| **0.6.9-rc.1** | **26.4** | Кандидат из этой ветки, не опубликованный релиз. |
| **0.6.8** | **26.4** | [Последний опубликованный стабильный JAR](https://github.com/ServChan/EasyPlaceFix/releases/tag/0.6.8). |
| **0.6.6-1.21.11** | **1.21.11** | [Отдельный backport](https://github.com/ServChan/EasyPlaceFix/releases/tag/0.6.6-1.12.11). В историческом URL опечатка; смотри на заголовок и имя JAR. |

Файл с пометкой **sources** не устанавливается в игру. Полная история находится в [CHANGELOG.md](CHANGELOG.md).

C JDK 25 запусти:

~~~powershell
.\gradlew.bat build
~~~

На Linux/macOS: ./gradlew build. Игровой файл кандидата: **build/libs/EasyPlaceFix-0.6.9-rc.1-mc26.4-fabric.jar**.

Форк [223225zzzkkk/easyplaceFix](https://github.com/223225zzzkkk/easyplaceFix) · [Исходники схем PhotoCraft](docs/media/source/) · [MIT](LICENSE)
