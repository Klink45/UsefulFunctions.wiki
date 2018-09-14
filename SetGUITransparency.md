## uf.SetGUITransparency(object, transparency, background, descendants)
Sets all of `object`'s GUI transparency values at once, such as `BackgroundTransparency`, `TextTransparency`, etc. 

`object` is the GUI object to set transparency to, `transparency` is the amount to set the transparency to. If `descendants` is `true`, the same transparency will be applied to `object`'s descendants as well. `descendants` can be `nil`. If `background` is set to `false`, this will not change the `BackgroundTransparency` of an object. `background` can also be `nil`.