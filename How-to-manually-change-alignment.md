## Intro
As much as the tool try to have accurate alignment, the result might not be what you want.\
However it is possible to change that yourself.

Inside the folder the generator, there is an ".ini" file. You can open that file with any text editor.\
In that file, you will directly see a section named "[common]", and under that, there is the 2 values you'll be interested in :
- Baseline
- Top

**Warning, when editing the file, do it in a text editor other than the default notepad, otherwise encoding may be changed and the game will have a bunch of ? instead of character.**

If you want to change those value so they are more accurate, follow the step by step explanation on how to do it :
## Step 1
First off, here is what "Top" and "Baseline" are :
- "Top" marks where the game will align the top of text to. This value should match the top of most characters unless they have ascenders.
- "Baseline" marks where text is bottom aligned to, or the line where text "sits" on. This value should match the bottom of most characters unless they have descenders.

Here is a quick visual of where they are :

<img alt="IniExplanation2x" src="https://github.com/Yasha-jin/EtternaFontGen/assets/68703144/86787a2d-f678-4b46-bf75-427f99f35c6e">

Those are where you'll want your value to be.

Now for how to get those value, you'll need to open one of the sheets the generator made.\
I highly recommend opening the "basic-latin" sheet.\
_I also personally recommend using paint.net for editing, but any software of your choice will suffice._

## Step 2
Most of the time, the best letter to find those value is the letter "Z" capitalized, so we'll need to focus it.\
First off, you will need to divide the height of the image by 6, so you are selecting the height of a character.\
Then, move the selection by the height of the selection times 3, so you are in the line for the "Z" character.\
And now, just zoom on it.

https://github.com/Yasha-jin/EtternaFontGen/assets/68703144/b50d4316-13f4-4bed-b05e-a73122258c60

## Step 3
Now that you have the "Z" selected, you will need to resize it to align it with the top of the character.\
The value you'll get is the value you'll use for the "Top" line in the .ini file.\
Once that is done, resize the selection to have the character inside of it, and align it with the bottom of it.\
The value you'll get is the value you'll use for the "Baseline" line in the .ini file.

Note: The "LineSpacing" value need to be the same value as the Baseline for proper spacing.

**Warning, if your image is a (doubleres), you will need to divide those value by 2 in the ini file, and they must be rounded.**

https://github.com/Yasha-jin/EtternaFontGen/assets/68703144/525e6a18-ab02-4ea9-96a2-962935b4ce15

## Bonus
You should now be done, and have proper alignment.\
However, you may also want to test the result more accurately in-game, as such, you can download this [Theme](https://github.com/Yasha-jin/Anomaly).

To setup the theme for checking font, create a folder named "Fonts" in it, and move the font folder you generated in it.\
Then create a "Common Large.redir" file alongside the folder, and put the path the .ini file of your folder inside of it.\
_Example if you named your font "Common Large" with a font size of 48 : Common Large 48px/Common Large 48px_

Now, inside this theme are a bunch of "Test" screen, the one we are interested in is the "FontAlignTest" screen, so click on that button.\
And now you will have a screen with different alignement, Top/Center/Bottom, with different language.\
Just look at the line to see if the result is what you want, if it is, goob job ! If not, play around with the value and see if there is a result you like.

https://github.com/Yasha-jin/EtternaFontGen/assets/68703144/094d8ba9-60f2-40b8-9ade-b4dbf4f27226