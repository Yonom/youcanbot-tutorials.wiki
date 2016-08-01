Most **values** are only accessible inside certain events, but some values are always accessible. These are called global values. They can be accessed anywhere inside your code.

# Puzzle Pieces

## is key pressed

![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/values/values_key_pressed.png)

Returns true if the given _key_ is currently pressed, otherwise false.

### Parameters:

* _Key_: The key to check.  

## get value of player

![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/values/values_player_get.png)

Returns the requested _value_ associated with the given _user id_. 

### Parameters

* _Value_: The value request. Must be one of the supported values from the list below.  
* _User id_: The user id of the user.  

### Supported Value Puzzle Pieces:
![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/values/values_userid.png)  
![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/values/values_username.png)  
![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/values/values_smiley.png)  
![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/values/values_goldcoins.png)  
![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/values/values_bluecoins.png)  
![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/values/values_x.png)  
![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/values/values_y.png)  
![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/values/values_speedx.png)  
![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/values/values_speedy.png)  
![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/values/values_horizontal.png)  
![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/values/values_vertical.png)  
![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/values/values_spacedown.png)  

## players

![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/values/values_players.png)

Returns an array with the user ids of every user.

## own player

![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/values/values_ownplayer.png)

Returns the user id of the bot.

## crown player

![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/values/values_crownplayer.png)

Returns the user id of the user carrying the crown, or -1.