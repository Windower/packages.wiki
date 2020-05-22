Windower 5 automatically maps characters encoded in Shift-JIS to Unicode equivalents. Special Final Fantasy XI-specific characters are mapped into the Unicode private use area.

* [Image Icons](#image-icons)
* [Control Code Extensions](#control-code-extensions)
* [Auto-translate Phrases](#auto-translate-phrases)
* [Unicode Latin-1 Supplement](#unicode-latin-1-supplementiso-8859-1-variants)
* [Unicode General Punctuation Variants](#unicode-general-punctuation-variants)

Image Icons
------
Shift-JIS | Unicode | Description
--- | --- | ---
0xEF 0x1F | U+E000 | Fire Element: ![Fire Element](images/icon_fire.png)
0xEF 0x20 | U+E001 | Ice Element: ![Ice Element](images/icon_ice.png)
0xEF 0x21 | U+E002 | Wind Element: ![Wind Element](images/icon_wind.png)
0xEF 0x22 | U+E003 | Earth Element: ![Earth Element](images/icon_earth.png)
0xEF 0x23 | U+E004 | Lightning Element: ![Thunder Element](images/icon_thunder.png)
0xEF 0x24 | U+E005 | Water Element: ![Water Element](images/icon_water.png)
0xEF 0x25 | U+E006 | Light Element: ![Light Element](images/icon_light.png)
0xEF 0x26 | U+E007 | Dark Element: ![Dark Element](images/icon_dark.png)
0xEF 0x27 | U+E008 | Auto-translate Start: ![Auto-translate Start](images/icon_at_green.png)
0xEF 0x28 | U+E009 | Auto-translate End: ![Auto-translate End](images/icon_at_red.png)
0xEF 0x29 | U+E00A | \[ON\] (English)
0xEF 0x2A | U+E00B | \[OFF\] (English)
0xEF 0x2B | U+E00C | \[Oui\] (French)
0xEF 0x2C | U+E00D | \[Non\] (French)
0xEF 0x2D | U+E00E | \[EIN\] (German)
0xEF 0x2E | U+E00F | \[AUS\] (German)

Control Code Extensions
------
Shift-JIS | Unicode | Description
--- | --- | ---
0x1E 0x*XX* | U+F601-U+F6FF | Color Group 1
0x1F 0x*XX* | U+F701-U+F7FF | Color Group 2
0x7F 0x31 | U+F800 | Wait for Enter
0x7F 0x31 0x*XX* | U+F8*XX* | Wait for Enter (*XX* second delay)

Auto-translate Phrases
------
Shift-JIS | Unicode | Description
--- | --- | ---
0xFD 0x*XX* 0x*YY* 0x*ZZ* 0x*WW* 0xFD | U+F0000-U+F7FFF | Dictionary Phrases (U+F0000 + Phrase ID)
0xFD 0x*XX* 0x*YY* 0x*ZZ* 0x*WW* 0xFD | U+F8000-U+FFFFD | Key Item (U+F8000 + Key Item ID)
0xFD 0x*XX* 0x*YY* 0x*ZZ* 0x*WW* 0xFD | U+100001-U+10FFFD | Item (U+100000 + Item ID)
0xFD 0x*XX* 0x*YY* 0x*ZZ* 0x*WW* 0xFD | U+100000 | Item (Gil; Special Case)
**Note:** Phrase, key item, and item IDs can be found in the associated resources files.

Unicode Latin-1 Supplement/ISO-8859-1 Variants
------
**Code Point + U+F300**

Shift-JIS | Unicode | Description
--- | --- | ---
0x87 0xC6 | U+F3A7 | Halfwidth Section Sign: §
0x87 0xC7 | U+F3A8 | Halfwidth Diaeresis: ¨
0x87 0xCF | U+F3B0 | Halfwidth Degree Sign: °
0x87 0xD0 | U+F3B1 | Halfwidth Plus or Minus Sign: ±
0x87 0xD3 | U+F3B4 | Halfwidth Acute Accent: ´
0x87 0xD5 | U+F3B6 | Halfwidth Pilcrow Sign: ¶
0x88 0x57 | U+F3D7 | Halfwidth Multiplication Sign: ×
0x88 0x77 | U+F3F7 | Halfwidth Division Sign: ÷

Unicode General Punctuation Variants
------
**Code Point - U+2000 + U+F400**

Shift-JIS | Unicode | Description
--- | --- | ---
0x87 0xB0 | U+F418 | Halfwidth Left Single Quotation Mark: ‘
0x87 0xB1 | U+F419 | Halfwidth Right Single Quotation Mark: ’
0x87 0xB2 | U+F41C | Halfwidth Left Double Quotation Mark: “
0x87 0xB3 | U+F41D | Halfwidth Right Double Quotation Mark: ”
0x88 0x99 | U+F420 | Halfwidth Dagger: †
0x88 0x9A | U+F421 | Halfwidth Double Dagger: ‡
0x88 0x98 | U+F426 | Halfwidth Horizontal Ellipsis: …
0x88 0x9C | U+F430 | Halfwidth Per Mille Sign: ‰
