This section is a work-in-progress (WIP).

In order to let Windows and Microsoft Word properly recognize the weight, you need to change some values and the font's metadata (specifically the name).

# Sans-serif fonts
Check out the [Wikipedia about this font's feature](https://en.wikipedia.org/wiki/Sans-serif).  
Example: SF Pro, SF Compact.

## Value
How to change: Example, find ``macStyle value`` in the .ttx file, change the value inside the quotation mark ``"`` into ``00000000 00000010``.  It'll look like this: ``<macStyle value="00000000 00000010"/>``

### Italic
<table><thead><tr><th></th><th>Change to</th></tr></thead><tbody><tr><td>macStyle value</td><td>00000000 00000010</td></tr><tr><td>fsSelection value</td><td>00000000 00000001</td></tr></tbody></table>



