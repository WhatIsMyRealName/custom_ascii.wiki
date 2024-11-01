With custom_ascii you can **convert an image into ASCII.**

# The available parameters are:
- `image`: Relative path to the image you want to convert.
- `block_size`: size (width) in pixels of the blocks to be converted into ASCII characters. The larger this parameter, the more accurate the final image will be, but the longer it will take to generate.
- `height_reduction_factor`: factor used to compensate for the distortion of the image during conversion, as ASCII characters are higher than they are wide. It is recommended not to change this parameter, except for very large images where the approximate default value would not be accurate enough.
- `fast`: to process the image more quickly. Requires `scipy`.
- `color`: the program starts by drawing the contours of the image. If `color` is `true`, the solid areas will also be converted with a more or less solid character to represent the light or dark character of the image at that point. Note that if the transition is progressive, you can have a symbol change without going through an edge.

# Comment
Maybe I'll add an option that will allow you not to have to search for the edges of the image. It will be faster and almost as accurate, but I wanted to do edge detection first.