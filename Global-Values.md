Most **values** are only accessible inside certain events, but some values are always accessible. These are called global values. They can be accessed anywhere inside your code.

# Puzzle Pieces

## is key pressed

![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/values/values_key_pressed.png)

Returns true if the given _key_ is currently pressed, otherwise false.

## get value of player

![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/values/values_player_get.png)

Returns the requested _value_ associated with the given _user id_. _Value_ accepts all user value blocks.

## players

![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/values/values_players.png)

Returns an array with the user ids of every user.

## own player

![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/values/values_ownplayer.png)

Returns the user id of the bot.

## crown player

![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/values/values_crownplayer.png)

Returns the user id of the user carrying the crown, or -1.