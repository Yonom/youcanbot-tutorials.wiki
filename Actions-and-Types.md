Actions allow you to interact with the game. 

_Note:_ Actions are sent to the server. Trying to run too many actions all at once might get you disconnected!

# Puzzle Pieces

## change smiley

![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/actions/actions_smiley.png)

Changes the bot's smiley to the given _smiley_.

### Parameters:
* _Smiley_: The new smiley. Must be one of the smiley types from the list below.

### Smiley Types:
![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/types/types_smiley.png)  
![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/types/types_smiley_id.png)  

## set god mode

![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/actions/actions_god.png)

Sets god mode to _enabled_'s value.

### Parameters:
* _Enabled_: Whether or not god mode should be enabled.

## chat

![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/actions/actions_chat.png)

Sends the given _message_ in chat.

### Parameters:
* _Message_: The message to send.

## quick chat

![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/actions/actions_autosay.png)

Sends the given _quick chat_.

### Parameters:
* _Quick chat_: The quick chat to send. Must be one of the quick chat types from the list below.

### Quick Chat Types:
![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/types/types_autotext.png)  

## press key

![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/actions/actions_key.png)

Presses the given _key_ located at the given _x_ and _y_ location.

### Parameters:
* _Key_: The key to press. Must be one of the key types from the list below.
* _X_: The horizontal location of the key block.
* _Y_: The vertical location of the key block.

### Key Types:
![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/types/types_key.png)  

## move to (simple)

![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/actions/actions_move_simple.png)

Moves to the given _x_ and _y_ location.

### Parameters:
* _X_: The horizontal player location.
* _Y_: The vertical player location.

## move to

![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/actions/actions_move.png)

Moves to the given _x_ and _y_ location, sets the speed to the given _speed x_ and _speed y_, the acceleration to the given _horizontal_ and _vertical_ and the space key state to the given _space down_.

### Parameters:
* _X_: The horizontal player location.
* _Y_: The vertical player location.
* _Speed x_: The horizontal player speed.
* _Speed y_: The vertical player speed.
* _Horizontal_: The horizontal player acceleration.
* _Vertical_: The vertical player acceleration.
* _Space down_: The space key state (jump).

## place block

![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/actions/actions_block.png)

Places a block on the given _layer_ at the given _x_ and _y_ location with the specified _id_.

### Parameters:
* _Layer_: The block's layer (foreground or background).
* _X_: The horizontal location of the block.
* _Y_: The vertical location of the block.
* _Id_: The block's id.

## delay

![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/actions/actions_timeout.png)

After the specified _delay_ executes the given _statements_.

### Parameters:
* _Delay_: Time to wait in milliseconds.
* _Statements_: Code to execute after waiting.

## timer

![](https://github.com/Yonom/youcanbot-tutorials/blob/master/wiki/actions/actions_interval.png)

After each _interval_ repeat the given _statements_.

### Parameters:
* _Interval_: Time between executing the _statements_.
* _Statements_: Code to execute after waiting.