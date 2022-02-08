The FAQs (Frequently Asked Questions) may be updated frequently as new questions arise. You can ask in the [Discussions](https://github.com/yell0wsuit/Apple-Fonts-Documentation/discussions) tab and choose "Q&A".

## How do I open the .dmg file on Windows?
Download [7-zip](https://www.7-zip.org/). Open .dmg file with it, then open the .pkg file. The font files are located in ``Payload~\.\Library\Fonts\``

## The font looks (too) blurry on Windows. How do I fix this?
The font is made with Apple's font rendering in mind, since Apple's platforms (and Linux) have better font rendering than Windows. This is something that Microsoft needs to fix their font rendering problems.

## I tried install the font on Windows, so I can use it on Microsoft Word. But the Bold and Italic styles feel wrong.
First of all, Apple's fonts are not meant to be used outside Apple's ecosystem. And they are made for Apple's platforms, that's why when installing on Windows they have problems with styling. This is caused by incorrect font metadata, Microsoft Word really _cares_ about metadata to apply the correct style. You can [change the metadata](https://github.com/yell0wsuit/Apple-Fonts-Documentation/wiki/Changing-the-font's-metadata-(WIP)) without scarifying the font's quality.

## When I install the Light, Heavy, ... weights, on Microsoft Word it uses those weights for Regular or completely messes up the weights.
This is because Windows doesn't recognize any other weights other than Regular and Bold, so you need to [change the metadata](https://github.com/yell0wsuit/Apple-Fonts-Documentation/wiki/Changing-the-font's-metadata-(WIP)). Thankfully, Windows recognizes the font family, as evidenced by the preinstalled font (e.g. [Segoe UI Variable](https://docs.microsoft.com/en-us/windows/apps/design/signature-experiences/typography)), so having many weights in the same family works.