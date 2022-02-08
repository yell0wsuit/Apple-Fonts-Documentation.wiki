This section is a work-in-progress (WIP).

In order to let Windows and Microsoft Word properly recognize the weight and italic style, you need to change some values and the font's metadata (specifically the name).

# Sans-serif fonts
Check out the [Wikipedia about this font's feature](https://en.wikipedia.org/wiki/Sans-serif).  
Example: SF Pro, SF Compact.

General rule: Only look for the macStyle and fsSelection values in the .ttx file.

## Value & name metadata

### Italic
**Value**:
<table><thead><tr><th>Find</th><th>Change to</th></tr></thead><tbody><tr><td>macStyle value</td><td>00000000 00000010</td></tr><tr><td>fsSelection value</td><td>00000000 00000001</td></tr></tbody></table>

General ways how to change: Look at the table. Example, find ``macStyle value`` in the .ttx file, change the value inside the quotation mark ``"`` into ``00000000 00000010``.  
It'll look like this: ``<macStyle value="00000000 00000010"/>``. Do the same for ``fsSelection value``.

**Name metadata**:
<table><thead><tr><th>Find</th><th>Original value</th><th>Change to</th></tr></thead><tbody><tr><td>&lt;namerecord nameID="2"</td><td>Regular Italic</td><td>Italic</td></tr><tr><td>&lt;namerecord nameID="4"</td><td>Regular Italic</td><td>Italic</td></tr><tr><td>&lt;namerecord nameID="17"</td><td>Regular Italic</td><td>Italic</td></tr></tbody></table>

***

### Bold
**Value**:
<table><thead><tr><th>Find</th><th>Change to</th></tr></thead><tbody><tr><td>macStyle value</td><td>00000000 00000001</td></tr><tr><td>fsSelection value</td><td>00000000 00100000</td></tr></tbody></table>

***

### Bold Italic
**Value**:
<table><thead><tr><th>Find</th><th>Change to</th></tr></thead><tbody><tr><td>macStyle value</td><td>00000000 00000011</td></tr><tr><td>fsSelection value</td><td>00000000 00100001</td></tr></tbody></table>

***

### Other weights (Light, Ultralight, etc.)
**Name metadata** (Ultralight for example. Can be done the same for the other weights):
<table><thead><tr><th>Find</th><th>Original value</th><th>Change to</th></tr></thead><tbody><tr><td>&lt;namerecord nameID="1"</td><td>[font name]</td><td>[font name] Ultralight</td></tr><tr><td>&lt;namerecord nameID="2"</td><td>Ultralight</td><td>Regular</td></tr><tr><td>&lt;namerecord nameID="16"</td><td>[font name]</td><td>[font name] Ultralight</td></tr><tr><td>&lt;namerecord nameID="17"</td><td>Ultralight</td><td>Regular</td></tr></tbody></table>

For the Italic variant, check the Italic value table above. Do not use Bold and Bold Italic variants.

***

# Serif fonts
Currently, only the New York font is serif.

Besides changing the macStyle and fsSelection values and name metadata, you'll also need to change the tags inside ``<panose>``. This allows Microsoft Word properly use italic style, otherwise it'll use oblique style (aka "faux" italic).

Thankfully, every Regular variant has the same value as follow:
<pre>
    &lt;panose&gt;
      &lt;bFamilyType value=&quot;2&quot;/&gt;
      &lt;bSerifStyle value=&quot;2&quot;/&gt;
      &lt;bWeight value=&quot;5&quot;/&gt;
      &lt;bProportion value=&quot;2&quot;/&gt;
      &lt;bContrast value=&quot;6&quot;/&gt;
      &lt;bStrokeVariation value=&quot;4&quot;/&gt;
      &lt;bArmStyle value=&quot;0&quot;/&gt;
      &lt;bLetterForm value=&quot;0&quot;/&gt;
      &lt;bMidline value=&quot;0&quot;/&gt;
      &lt;bXHeight value=&quot;4&quot;/&gt;
    &lt;/panose&gt;
</pre>

Replace the old ``<panose>`` values with the one above (don't duplicate it).