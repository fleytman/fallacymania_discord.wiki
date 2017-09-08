Для того чтобы запустить чат-бот fallacymania_discord на Windows надо:
1) Скачать последнюю сборку для Windows https://github.com/fleytman/fallacymania_discord/releases
2) Разархивировать в пустую директорию, например C:\fallacymania_discord
3) Получить токен. Для этого надо:

3.1) Перейти по адресу https://discordapp.com/developers/applications/me/create

3.2) Ввести имя приложения

3.3) Нажать на "Create App"
![](https://i.imgur.com/mzIJf6C.png)
3.4) После этого надо создать бота нажав на "Create a Bot User"
![](https://i.imgur.com/sf2VU62.png)
3.5) Чтобы увидеть токен надо нажать "click to reveal" (не показывайте никому токен)
![](https://i.imgur.com/4DRctHo.png)
3.6-3.8) Скопировать строку с токеном в файл token.txt
![](https://i.imgur.com/GOJWQOJ.png)

4) Теперь можно запустить fallacymania_discord.exe
Если файл не запустился, возможно проблема с сертификатом и следует через IE зайти на https://discordapp.com

5) Осталось только добавить бота к себе на сервер
Для этого надо скопировать вставить в адресную строку 
```https://discordapp.com/oauth2/authorize?client_id=CLIENT_ID&scope=bot&permissions=3072```
И заменить CLIENT_ID на client_id бота (на шаге 3.4 появляется)
Будет выглядеть как-то так
```https://discordapp.com/oauth2/authorize?client_id=355588764610854912&scope=bot&permissions=3072```

После того как ввели адрес, следует перейти по нему, появится такая страница

![](https://i.imgur.com/h7MBOUB.png)

На этой странице надо выбрать сервер из списка серверов и нажать "Authorize"

После этого чат бот должен появится на вашем сервере в discord.