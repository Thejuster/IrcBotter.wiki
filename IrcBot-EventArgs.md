File structure **IrcBot.cs**

### Default Engine Method

```csharp

        /// <summary>
        /// When user send to bot a private message
        /// </summary>
        /// <param name="sender">Sender</param>
        /// <param name="e">Arguments</param>
        void engine_OnPrivateMessage(object sender, IrcEngine.OnPrivateMessageArgs e)
        {
           //ToDo
        }



        /// <summary>
        /// When user write a command
        /// </summary>
        /// <param name="sender">Sender</param>
        /// <param name="e">Arguments</param>
        void engine_OnCommand(object sender, IrcEngine.OnCommandArgs e)
        {
            //ToDo           
        }


 

        /// <summary>
        /// When server say message from the client
        /// </summary>
        /// <param name="sender"></param>
        /// <param name="e"></param>
        void engine_OnServerMessage(object sender, IrcEngine.OnServerMessageArgs e)
        {
            //ToDo
        }



        
        /// <summary>
        /// On Quit Event
        /// </summary>
        /// <param name="sender"></param>
        /// <param name="e"></param>
        void engine_OnQuit(object sender, IrcEngine.OnQuitEventArgs e)
        {
            //ToDo
        }




        /// <summary>
        /// On user Join
        /// </summary>
        void engine_OnJoin(object sender, IrcEngine.OnJoinEventArgs e)
        {
           //ToDo
        }




        /// <summary>
        /// On user connected at same channel for the bot
        /// say a message
        /// </summary>
        /// <param name="sender">Client</param>
        /// <param name="e">Operation</param>
        void engine_OnMessage(object sender, IrcEngine.OnMessageEventArgs e)
        {      
           //ToDo
        }


```