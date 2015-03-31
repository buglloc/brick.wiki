Brick обладает простой поддержкой интеграции с внешними приложениями на основе D-Bus. D-Bus выбран по многим причинам, но главные - наличие биндингов практически для всех языков и большая распространенность в экосистеме GNU/Linux.
На текущий момент в D-Bus доступно совсем не много, это простое управление приложением: 
 * `org.brick.Brick.AppInterface::UserAway()` - сообщить что пользователь отошел. Удобно, например, посылать перед блокировкой экрана, что бы был установлен корректный статус Away
 * `org.brick.Brick.AppInterface::UserPresent()` - аналогично UserAway, только сообщить о том что пользователь вернулся
 * `org.brick.Brick.AppInterface::ShowAddAccountDialog (b:switch_on_save)` - показать диалог добавления нового аккаунта. switch_on_save сообщает нужно ли переключиться на него после сохранения 
 * `org.brick.Brick.AppInterface::ShowAccountsDialog()` - показать диалог списка аккаунтов 
 * `org.brick.Brick.AppInterface::Quit()` - Выйти:-) 

 * `org.brick.Brick.AppWindowInterface::Hide()` - свернуть Brick в system tray/indicator
 * `org.brick.Brick.AppWindowInterface::Present()` - отобразить Brick
 * `org.brick.Brick.AppWindowInterface::ToggleVisibility()` - изменить состояние отображения главного окна. Аналогично паре Hide + Present в зависимости от текущего состояния

И несколько событий: 
 * `org.brick.Brick.AppInterface::IndicatorBadgeChanged (i:badge, b:important)` - изменено кол-во новых сообщений 
 * `org.brick.Brick.AppInterface::IndicatorStateChanged (s:state)` - изменено состояние индикатора. Сейчас поддерживаются "offline", "online", "dnd", "away", "flash" и "flash-important"
 * `org.brick.Brick.AppInterface::IndicatorTooltipChanged (s:text)` - изменен тултип индикатора 

Вы всегда можете посмотреть его сами вызвав метод `org.freedesktop.DBus.Introspectable.Introspect` для нужного объекта (`/org/brick/Brick/App` и `/org/brick/Brick/AppWindow`). 
Так же, пока в основном в целях демонстрации, существует простой скрипт-клиент [brick_client.py](/buglloc/brick/blob/master/stuff/brick_client.py) для управления Brick. Возможно, чуть позже он так же будет включен в пакеты для Ubuntu и ArchLinux.
Работает очень просто, на вход принимает одну их команд:
```
brick_client.py {present,hide,toggle,user_away,user_present,watch,introspect}
```
Т.е. если вам, например, нужно установить статус "отошел" при блокировке экрана - достаточно вызвать: 
```
brick_client.py user_away
```
При этом будет выведено отладочное сообщение (пока в основном в диагностических целях) и зафаерится правильное событие для JavaScript части: 
```
[0208/234700:INFO:dbus_protocol.cpp(60)] Bus method org.brick.Brick.AppInterface::UserAway called
```
Не исключено, что когда появится поддержка решений marketplace, это же API появится и в D-Bus:-) 
