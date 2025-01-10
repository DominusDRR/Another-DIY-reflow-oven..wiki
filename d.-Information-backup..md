The information that needs to be backed up, for now I think there are two types.

1. The temperature and its duration times
2. The PID control constants.

The temperature curve has 4 important points

![](https://scontent.fuio10-1.fna.fbcdn.net/v/t39.30808-6/473035817_10162528433577342_3473921982719351811_n.jpg?_nc_cat=108&ccb=1-7&_nc_sid=127cfc&_nc_ohc=k6T6lAwZ7jAQ7kNvgEzPikV&_nc_zt=23&_nc_ht=scontent.fuio10-1.fna&_nc_gid=AIpzvi4NFcR6_nE28YcYOZo&oh=00_AYCpyDreXGXV4Ano2FTjEUNDxEroniWHZxMGDGARz5vaWQ&oe=67861E3F)

The constants are 32-bit float type, so 4 bytes of each are needed.

So, we have a table that should hold that information and it looks like this image.

![](https://scontent.fuio10-1.fna.fbcdn.net/v/t39.30808-6/473132689_10162528436147342_1066781501980908943_n.jpg?_nc_cat=108&ccb=1-7&_nc_sid=127cfc&_nc_ohc=WPN5pfuAqKwQ7kNvgEEazXo&_nc_zt=23&_nc_ht=scontent.fuio10-1.fna&_nc_gid=ABdgQxDDlbUmQo1ojgWtL10&oh=00_AYCCrNX3K_Ybps_YtybIeM9vj2Cfh8iYzV-_0BDT_Z2RUQ&oe=67861E89)

The last two bytes correspond to the 16-bit CRC value of all the previous values. This way, it can be determined that everything stored in the 24 bytes is something useful and logical.

I think it will stay like this for the moment, I was thinking that possibly there should be "more temperature curves" with their important points and maybe different constants for other PID controllers, but for the moment I will leave it like this.



