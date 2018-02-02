At file **programs.cs** 

```csharp

 WindowManager.UpdateWindow(100, 48);                         //Set Console Size
 WindowManager.SetWindowTitle("IRCBotter");                  //Set Console Title
 IrcBot bot = new IrcBot(host, port, "#test", "IrcBotter");  //Host, port, Channel, BotName
 bot.plugs = plugs;                                          //Passing to IrcBot.Plugin loaded in first time
 new Client(host, port,bot);                                 //Starting Client Terminal Screen

```

At this point now you bot are online.

![screen](https://camo.githubusercontent.com/93e80029f6b554408aec5594accc83b8129e609d/687474703a2f2f706963686f737465722e6e65742f696d616765732f323031382f30322f30322f63353037643432353331623766616430393336356530363532646261343766372e706e67)