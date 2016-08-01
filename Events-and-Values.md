Events run the code below them when something happens and allow your bot to react to players' actions. Each event supports a different set of values that can be accessed. 

_Hint:_ [Global values](Global-Values) are always accessible.

# Puzzle Pieces

## on bot run

![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/events/events_start.png)

Raised when the bot is started.

### Available values: 
None.

## on player join

![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/events/events_join.png)

Raised when a player joins the room.

### Available values:  
The user's id ![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/values/values_userid.png)  
The user's username ![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/values/values_username.png)  
The user's x position ![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/values/values_x.png)  
The user's y position ![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/values/values_y.png)  
The user's smiley ![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/values/values_smiley.png)  

## on player leave

![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/events/events_leave.png)

Raised when a player leaves the room.

### Available values:  
The user's id ![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/values/values_userid.png)  
The user's username ![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/values/values_username.png)  

## on smiley change

![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/events/events_smiley.png)

Raised when a player changes their smiley.

### Available values:  
The user's id ![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/values/values_userid.png)  
The user's username ![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/values/values_username.png)   
The user's smiley ![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/values/values_smiley.png)  

## on chat

![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/events/events_chat.png)

Raised when a player sends a chat message.

### Available values:  
The user's id ![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/values/values_userid.png)  
The user's username ![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/values/values_username.png)   
The chat message ![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/values/values_message.png)  

## on private message

![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/events/events_pm.png)

Raised when a player sends a private message to the bot.

### Available values:  
The user's id ![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/values/values_userid.png)  
The user's username ![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/values/values_username.png)   
The private message ![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/values/values_message.png)  

## on quick chat

![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/events/events_autotext.png)

Raised when a player sends a quick chat.

### Available values:  
The user's id ![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/values/values_userid.png)  
The user's username ![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/values/values_username.png)   
The quick chat message ![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/values/values_message.png)  

## on move

![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/events/events_move.png)

Raised when a player moves.

### Available values:  
The user's id ![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/values/values_userid.png)  
The user's username ![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/values/values_username.png)   
The user's x position ![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/values/values_x.png)  
The user's y position ![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/values/values_y.png)  
The user's horizontal speed ![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/values/values_speedx.png)  
The user's vertical speed ![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/values/values_speedy.png)  
The user's horizontal acceleration ![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/values/values_horizontal.png)  
The user's vertical acceleration ![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/values/values_vertical.png)  
The user's the space key state (jump) ![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/values/values_spacedown.png)  

## on crown

![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/events/events_crown.png)

Raised when a player collects the crown.

### Available values:  
The user's id ![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/values/values_userid.png)  
The user's username ![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/values/values_username.png)  

## on coin

![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/events/events_coin.png)

Raised when a player collects a coin.

### Available values:  
The user's id ![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/values/values_userid.png)  
The user's username ![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/values/values_username.png)  
The user's gold coins ![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/values/values_goldcoins.png)  
The user's blue coins ![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/values/values_bluecoins.png)  
The coin's x position ![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/values/values_x.png)  
The coin's y position ![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/values/values_y.png)  

## on key press

![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/events/events_hide.png)

Raised when a player hits a key, or when a timedoor expires.

### Available values:  
The user's id or -1 ![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/values/values_userid.png)  
The user's username or null ![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/values/values_username.png)  
The key ![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/values/values_key.png)  

## on key release

![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/events/events_show.png)

Raised when a key resets.

### Available values:  
The key ![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/values/values_key.png)  