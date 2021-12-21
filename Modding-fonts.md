Colobot: Gold Edition use 5 fonts files from DejaVu Sans family. The filenames match fonts names, profits of this approach are explained [here](https://github.com/colobot/colobot-data/pull/31#issuecomment-317333037), but on the other side it means that fonts are somehow hardcoded into game. This caused issues when player would want to switch to any other font family, because you had to rename files to DejaVu Sans family font, even though in fact you were using Arial, Courier or Times New Roman.

**Since Colobot: Gold Edition release 0.1.12 you can easily configure them with single file.**

All you need to do is:

1. Create file named `fonts.ini`
2. Fill the file according to the given scheme:

```
FontCommon = yourfont.ttf
FontCommonBold = yourfontbold.ttf
FontCommonItalic = yourfontitalic.ttf
FontStudio = yourstudiofont.ttf
FontStudioBold = yourstudiofontbold.ttf
FontStudioItalic = yourstudiofontitalic.ttf
FontSatCom = yoursatcomfont.ttf
FontSatComBold = yoursatcomfontbold.ttf
FontSatComItalic = yoursatcomfontitalic.ttf
```

Now all you need is to provide these files alongside with `fonts.ini` file, engine cannot read system fonts storage (yet). Load them inside `/data/fonts/` directory, or (more recommended) inside modification directory `/mods/modname/fonts/`.

And voila:
![Imgur](https://i.imgur.com/UD4vZAx.png)
Working like a charm.