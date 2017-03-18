## uf.ImageBoxYN(player, img, b1text, b2text, bottomtext)
Displays an image to the player with yes or no buttons. All arguments after `img` are optional, `b1text` is the text the blue button will have and `b2text` is the text for the gray one. `bottomtext` displays a text at the bottom of the image in case needed.

Returns `true` or `false` depending on which button the player clicks.

`img` should be a string with the proper image link.

Images should be 558x544 pixels to avoid stretching.

![Image](http://i.imgur.com/ybk4nlH.png)