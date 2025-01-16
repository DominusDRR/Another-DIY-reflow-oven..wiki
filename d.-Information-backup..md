The information that needs to be backed up, for now I think there are two types.

1. The temperature and its duration times
2. The PID control constants.

The temperature curve has 4 important points

![](https://pbs.twimg.com/media/Ghazo9ZWAAAlgy8?format=jpg&name=large)

The constants are 32-bit float type, so 4 bytes of each are needed.

So, we have a table that should hold that information and it looks like this image.

![](https://pbs.twimg.com/media/Gha3WOhWgAAckxg?format=png&name=small)

The last four bytes correspond to the 36-bit CRC value of all the previous values. This way, it can be determined that everything stored in the 28 bytes is something useful and logical.

I think it will stay like this for the moment, I was thinking that possibly there should be "more temperature curves" with their important points and maybe different constants for other PID controllers, but for the moment I will leave it like this.



