## Formatting is pretty straight forward. I will just separate this section into tasks I used and briefly go over the syntax of each.

### Headings
`$ws1.Cells.Item(2,2) = 'Last Name'`
Set the cell at row 2 column 2 to 'Last Name'

### Font
*For font and fill, I set* `$rng = $ws1.Range("B2","E2")` *so that I could format a range of cells instead of doing each one individually.*
`$rng.Font.Bold = $True`
You can use this same syntax for font name, color, size, etc. [This article ](https://learn-powershell.net/2012/12/20/powershell-and-excel-adding-some-formatting-to-your-report/)is how I learned and it contains a lot of good examples.

### Fill
`$rng.Interior.ColorIndex = 33`
Color codes can be found [here](http://dmcritchie.mvps.org/excel/colors.htm).

### Auto Fit
`$usedRange = $ws1.UsedRange`	
`$usedRange.EntireColumn.AutoFit() | Out-Null`
This will change the size of the column so that all the information entered is displayed. 
