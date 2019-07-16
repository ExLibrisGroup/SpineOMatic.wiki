Click a panel name (**Print Setup**, **Call Number Format**, **Label Prefixes**, **Current XML**, **Alma Access**, or **Reports**) to access the features of that panel.
## Print Setup Panel
This panel allows you to specify the type of printer, the font and font size, orientation, and margins to be used for printing labels.
### Label Maximums
You can specify the maximum number of lines allowed per label, and the maximum number of characters allowed per line. If the typical 1” x 1.5” spine labels are being printed, only seven or eight lines will fit vertically on the label, and eight or nine characters will fit across (depending on the print font and size). Enter those values in the Lines/label and Chars/line boxes. If these values are exceeded when a label is rendered in the Output Box, a warning message will appear. The label can then be manually corrected, if necessary. When creating large custom labels, these values must be adjusted to accommodate the longer lines.
### Printer Type
Select the printer type, either **Single label desktop**, **Batch print**, or **FTP Label Printer**.

**Printer type: Single Label Desktop**

This setting is generally used for dedicated thermal, ink jet or dot matrix label printers that are directly connected to the workstation.

See the kinds of labels that are being printed.

![](https://github.com/ExLibrisGroup/SpineOMatic/blob/master/images/printersetuppanel.png)

Click “…” to view and select any printer or font installed on the workstation.

Specify the positions on the label where printing will start, in inches or centimeters.

Select portrait or landscape orientation.

Set maximum number of characters & lines allowed for the labels.

Use a Windows batch file to process the label.

The label format (from the Call Number Format panel) is shown on the Print Setup panel. In this example, the “Spine” label format is in effect. Other options include “Custom,” “Custom Flag Slips,” or “Pocket Labels.”

Values for margins are in inches, and decimal fractions are permitted. In the example above, the top margin will be 1/10th of an inch below the physical top of the label, and the left margin will be indented 1/10th inch. The line spacing is set to separate each vertical line by 2/10th inch.

**SpineOMatic assumes that the Windows print drivers for the various desktop printers have been configured via the Windows Control Panel to work with spine label stock, that label dimensions have been set, and so on. Windows printer defaults and print preferences settings are not set or changed by SpineOMatic.**

![](https://github.com/ExLibrisGroup/SpineOMatic/blob/master/images/printertype.png) **Note also that if Windows print driver settings are changed while SpineOMatic is running, you must close and restart SpineOMatic for it to pick up the new driver settings.**

**Printer type: Batch Print**

This option should be selected when a laser printer is being used to print a batch of spine labels on multi-label sheets. In this example the printer selected is a networked laser printer. The top and left margin settings apply to the overall printed page, and can be adjusted to offset the printed array of labels left or right and up or down so that the printing aligns correctly over the labels on the sheet. Line spacing applies to all labels.

The "Rows" and "Columns" must be set to match the arrangement of the labels on the laser printer paper. In this example there are 8 vertical columns and 5 horizontal rows. Each label is 1.0 inches wide, with no horizontal gap (0.0) between them. The labels are 2.0 inches high, again with no vertical gap separating them.

As spine labels are created they are stored in one of three batches. The batch number can be selected by clicking the up/down arrows until the number 1, 2 or 3 appears in the **Batch#** box. Any entries that are already in the selected batch appear in the display window, and the number of entries is shown alongside. (In the display window, a line of equal signs (=======) separates each label.)

_Labels are printed with the margins, orientation, and other settings that are in effect at the time of printing, and not the settings that were in effect when the labels were added to the batch._

Batches are not cleared when SpineOMatic closes, so batches can be accumulated over multiple scanning sessions. A batch can be cleared by selecting it and then clicking the “clear batch” button. If you verify the action, the batch will be erased.

As each barcode number is scanned it is stored in the selected batch (if **Auto Add** has been selected), or it will be sent to the selected batch when the button (“**Add to batch #3**”) is clicked. The number shown on the button always matches the batch number that has been selected in the setup panel. To print the batch of labels, click the **Preview/Print** button. A preview of the print job will appear in a separate window:

![](https://github.com/ExLibrisGroup/SpineOMatic/blob/master/images/printpreview.png) The preview can be displayed in single- or multi-page views, and magnified to verify proper alignment on the page. If adjustments need to be made to the spacing, rows or columns, click the **Close** button, change the settings, and Preview/Print again. **To print**, click the printer icon in the upper left corner of the Preview window.

The “**Start printing on label sheet at:**” option allows you to print to a sheet of labels that has been partially used. Specify the row and column of the first available label and batch printing will begin at that label.

**Printer type: FTP Label Printer**

This method of printing is described in the Appendix at the end of this report. _It’s unlikely that this method would be widely used in other libraries, but it was required because our CAB industrial label printer model did not have a USB port and Windows print driver._

**The “viados.bat” Option**

Printing to legacy dot-matrix tractor-feed printers can sometimes be a challenge with Windows. To provide a possible solution, SpineOMatic can send the label text to a DOS-style batch file that you create. Batch commands can access LPT and COM ports or networked printers, create and store files, run VBScript programs, or anything else that can be done at the Window CMD> prompt. Use of this option will require expertise in creating batch files. See the Appendix for complete details.
### Multi-label Printing
![](https://github.com/ExLibrisGroup/SpineOMatic/blob/master/images/multilabel1.png)
When printing multiple copies of a label to the Desktop printer, a counter shows how many labels have been sent to the print queue. You can click the “Stop Printing” button to prevent more labels from being sent to the queue. (Note that labels are sent to the queue much faster than they are physically printed.)

![](https://github.com/ExLibrisGroup/SpineOMatic/blob/master/images/multilabel2.png)![](https://github.com/ExLibrisGroup/SpineOMatic/blob/master/images/multilabel3.png)

When sending multiple labels via Batch or FTP printing, there is no option to stop. But when more than 5 copies are specified a warning box pops up to confirm that you want to proceed with printing.
## Call Number Format Panel
This panel allows you to select the type of label to be created, and the fields in the item XML file that will used to create it.

![](https://github.com/ExLibrisGroup/SpineOMatic/blob/master/images/callnumberpanel.png)

### Label Type: Spine
Selecting the “Spine” option will create a book spine label. You may have SpineOMatic parse the call number, taken from the "**<call_number>**" element in the XML file, or you can select Ex Libris's parsing obtained from the "**<parsed_call_number>**" elements. You may also include **holdings information** on the label, taken from either the "**<issue_level_description>**", or from Ex Libris’ **<parsed_issue_level_description>**. Any other field from the Alma XML file can be included at the end of the spine label, such as **<copy_id>** or **<library_name>**.

A few parsing examples are shown below:

**QA76.73 .J38 H674 2006** 
`QA`
`76.73`
`.J38`
`H674`
`2006`

**QE351 .E35 v.8:no.2(2012:Apr.)**
`QE`
`351`
`.E35`
`v.8`
`no.2`
`(2012:`
`Apr.)`

**QD251 .R62 v. 4 pt. K**
`QD`
`251`
`.R62`
`v. 4`
`pt. K`

### Label type: Custom
Two different user-defined custom labels can be created and stored in SpineOMatic. One type appears when the “Flag slips” option is checked, and another type appears when it is unchecked. Custom labels may be constructed using any elements from the XML file (along with a special element called **<current_date>** that contains the current date).

![](https://github.com/ExLibrisGroup/SpineOMatic/blob/master/images/callnumcustom.png)
When the **Custom** label type is selected, no parsing is performed for the call number and holdings elements, unless you explicitly use formatting characters (see below). The data elements specified in the selection box are printed as they appear in the XML file. Each element is printed on a separate line.

To create this label, Print type was set to Single Label Desktop, Chars/line was set to 40, and orientation was set to Landscape.

`QE351 .E35`
`v.8:no.2(2012:Apr.)`
`06/11/2014`
`O’Neill`
`Current Periodicals`

**Label Formatting**

By default, the XML element names or raw text that you specify in the “**XML sources**” box and the “**Include other value**” box (in the Spine option) are printed as they are in the XML record. SpineOMatic lets you control how these XML elements display. Each of the element names can be preceded by special characters that control how the elements are printed. These characters are: **!, ~, =, %, #, ^, *, +** and a string of characters between double quotes: “**….**”.

The codes, along with a brief description, are displayed by clicking the “**these codes**” link on the Call Number Format panel. Click X to hide the codes.

![](https://github.com/ExLibrisGroup/SpineOMatic/blob/master/images/labelformat1.png)

**!** before an element causes the item to be printed as a barcode on the label, in the font and size that you have selected for the “Barcode font.” The text of the barcode is printed below the actual barcode. For example, the custom label: 
![](https://github.com/ExLibrisGroup/SpineOMatic/blob/master/images/labelformat2.png)
Creates this printed label:

**~** (a tilde) before an element name (or a line of free text) causes a blank line to be inserted before the element is printed.

**%** is used only before call number elements, either from an XML source, or entered as free text. This code parses the call number based on the **<call_number_type>**” that is in the item’s XML record, or by using the LC parser if the call number is entered as free text.

**=** causes the line to wrap based on the “**wrap to label width:**” value. This value can only be set or changed when you click “these codes” to reveal the formatting codes. Labels always honor the Maximum lines per label and characters per line specified in the Print Setup panel, but the “=” code allows you to wrap long lines in a way that is appropriate for your labeling application. When using Batch Print mode, the label width on the Printer Setup page should be equal to or greater than this “wrap to label width” value.

**#** is only used before holdings data (typically the **<issue_level_description>**). It causes the XML element, or the free text string, to be parsed by SpineOMatic’s Holdings parser.

**^** suppresses the line break that follows an element. Normally, each element of a custom label prints on a separate line. Using the caret (^) formatting character suppresses the line break. The following field will not print on a separate line, but will follow the caret field separated by a space.

**“…” (quoted text)** prepends the text between the quotation marks to the element. The quotation marks do not appear in the printed text. If there is an extra or a missing quote, an error message will warn of unbalanced quotation marks.

***** prevents a field from printing if it is blank, or if it is one of up to three user-specified values. In the example above, if the value is blank, “0” or “1”, the field will not appear on the label.

**+** is used **only** with a **<location_name>** element. Instead of printing the verbatim text of the **<location_name>** from the XML file, the + code looks up the **<location_name>** in the Label Prefix table (described further down in this report), along with the **<library_name>** for the item. If an entry is found, the label prefix text (following the “=”) is printed. This allows you to add line breaks to a lengthy location name by using the semicolon line break character:

![](https://github.com/ExLibrisGroup/SpineOMatic/blob/master/images/labelformat3.png)

In this example, the **<location_name>** is “Information Desk 4 hour loan”, which is too long to fit on the labels. By adding **semicolons** to the label prefix text portion of the entry, the label text prints with line breaks:

`Information`
`Desk`
`4 hour`
`loan`

Multiple formatting codes can be added to the beginning of a field, but using both **%** and **#** together would not produce useful results. Adding **~** and **%** before a call number element would be acceptable, since it would print a blank line followed by several lines of the parsed call number. Here is an example that uses several elements and formatting characters:

![](https://github.com/ExLibrisGroup/SpineOMatic/blob/master/images/labelbarcode.png)
![](https://github.com/ExLibrisGroup/SpineOMatic/blob/master/images/customerbarcode.png)

Note that the “**Include other value**” box in the Spine label option also allows you to use these formatting characters. In the example below, the library name will be added at the bottom of the printed label, preceded by a blank line due to the tilde (**~**):

![](https://github.com/ExLibrisGroup/SpineOMatic/blob/master/images/labelsetup1.png)![](https://github.com/ExLibrisGroup/SpineOMatic/blob/master/images/samplelabel1.png)

In the following example, the **<copy_id>** XML element has been added to the spine label. The **<copy_id>** value in the XML file is “**2**”, and the quoted text **copy:** has been added to that value on the spine label. The tilde (**~**) formatting character adds the blank line.

![](https://github.com/ExLibrisGroup/SpineOMatic/blob/master/images/labelsetup2.png)![](https://github.com/ExLibrisGroup/SpineOMatic/blob/master/images/samplelabel2.png)

In the example below, the **<copy_id>** returned “**00000**”, but because the ***** (asterisk) formatting code included “0” as an exception, neither the zeroes nor the quoted text “**copy:** ” appears on the label.

![](https://github.com/ExLibrisGroup/SpineOMatic/blob/master/images/labelsetup3.png)![](https://github.com/ExLibrisGroup/SpineOMatic/blob/master/images/samplelabel3.png)
### Custom Flag Slips
_Note: The Flag slips option was originally designed as a set of default values that printed slips for items that could not have adhesive labels attached, such as rare books or other archival materials. But you can change the delivered flag slips defaults and create any label you like. In effect, there are simply two kinds of user-defined custom labels: one that appears when the “Flag slips” option is checked, and the other that appears when it is unchecked._

The default “Flag slips” XML sources are:

![](https://github.com/ExLibrisGroup/SpineOMatic/blob/master/images/customflag.png)

To use the flag slips option, scan items and store them in a batch for later printing. “**SpineOMatic parsing**,” “**Custom**” and “**Print flag slips**” options must be selected in the Call Number Format panel prior to saving the items in the batch.

To print the slips, you must select the batch number in which they were stored, and again select the **Custom** label type and “**Print flag slips**” options in the Call Number Format panel. **_When “Print flag slips” is checked, the printing defaults (margins, orientation, rows, columns, etc.) are changed to those required by the pre-defined flag slip format._** The “XML sources” also change to a set of values that are optimal for flag slip production. You can make changes to these settings to ensure that four slips print properly on your particular printer. These settings will be preserved when you print flag slips in the future.

**_When “Print flag slips” is unchecked, the standard margin settings and XML sources are restored._**

![](https://github.com/ExLibrisGroup/SpineOMatic/blob/master/images/customflagslip.png)

Each slip is approximately 2.7” wide and 7” long. Four slips are printed in landscape mode on 8.5” by 11” paper, with vertical lines separating each slip. The slips are then cut along these lines for insertion into books.

This example of a typical flag slip uses the **!<barcode>** element, which prints a barcode in the selected barcode font (due to the “!”). The text of the barcode is printed under the bar symbol.

The **~<library_location>** is preceded by a blank line (due to the "\~"), and that is followed by the **%<call_number>** (parsed, due to the “%”), and holdings from **#<issue_level_description>**, parsed due to the “#”). Finally, the **~=<title>** of the item is printed, again preceded by (~) a blank line, and wrapped (=) based on a 2.7” label width.

When you’re ready to print the slips, select the Batch, select **Custom**, check **Print flag slips**, and then **click the Preview/Print button**. You should see pages containing 4 flag slips in landscape format. After printing, the slips must be cut along the vertical lines and placed in the items.

![](https://github.com/ExLibrisGroup/SpineOMatic/blob/master/images/printflagslips.png)
### Pocket Label Sets
SpineOMatic produces pocket labels sets in standard OCLC SLB, SL4 and SL6 formats, or in a user-defined format. The standard formats produce one parsed spine label, and one or two pocket labels, either single- or double-spaced, displaying call number, author and title. Below are the standard formats, with links to the OCLC documents that define them.

SLB: One pocket label, single spaced
SL4: Two pocket labels, single spaced
SL6: Two pocket labels, double spaced

The **user-defined** format prints one parsed spine label and one or two pocket labels containing up to four elements from the item’s XML file. You can also specify the line spacing of each element.

Labels can be printed on continuous forms with a desktop printer, or stored in batches to be printed on multi-label laser printed sheets.

**Examples**

SLB
![](https://github.com/ExLibrisGroup/SpineOMatic/blob/master/images/slb.png)![](https://github.com/ExLibrisGroup/SpineOMatic/blob/master/images/slbex1.png)![](https://github.com/ExLibrisGroup/SpineOMatic/blob/master/images/slbex2.png)

SL4
![](https://github.com/ExLibrisGroup/SpineOMatic/blob/master/images/sl4.png)![](https://github.com/ExLibrisGroup/SpineOMatic/blob/master/images/sl4ex1.png)![](https://github.com/ExLibrisGroup/SpineOMatic/blob/master/images/sl4ex2.png)![](https://github.com/ExLibrisGroup/SpineOMatic/blob/master/images/sl4ex3.png)

SL6
![](https://github.com/ExLibrisGroup/SpineOMatic/blob/master/images/sl6.png)![](https://github.com/ExLibrisGroup/SpineOMatic/blob/master/images/sl6ex1.png)![](https://github.com/ExLibrisGroup/SpineOMatic/blob/master/images/sl6ex2.png)![](https://github.com/ExLibrisGroup/SpineOMatic/blob/master/images/sl6ex3.png)

The user-defined pocket label option is described in detail following the print setup section below.

**Setup**

In the Call Number Format panel, select the label type (**Spine** or **Custom**) that will be used to create the parsed call number that will be printed in the spine label portion of the pocket label set. In this example, SpineOMatic’s label parsing will be used.

![](https://github.com/ExLibrisGroup/SpineOMatic/blob/master/images/pocket1.png)

Then click the **Pocket Labels** checkbox to open the pocket label setup panel.

![](https://github.com/ExLibrisGroup/SpineOMatic/blob/master/images/pocket2.png)

Select “**SLB**” to request one pocket label, single spaced.

To test the process, select “**Review**” mode, and scan a barcode number. A spine label will be parsed into the output box, and a pocket label of the type requested will be displayed in the pocket label box. The spine label and/or the pocket label can be edited, if necessary. _If you select a format that creates two pocket labels (such as SL4 or SL6), only one will appear in the pocket label box, but two will be printed._

**Print Setup**

There are a couple of additional settings required when printing pocket labels, and a few points to keep in mind when setting up for batch printing.

When using a **desktop printer with continuous label stock**, the only extra settings are the “Pocket label distance from left margin,” and, if you’re printing two pocket labels, the vertical “distance between top lines” of the two labels.

On the **Print Setup** panel, the Left Margin is set so that the spine label prints at the desired location.

On the **Pocket Label** panel, the “_Distance from left margin_” is the offset from the left margin where the pocket label text starts, usually slightly more than 1 inch.

The Top Margin is where printing begins vertically.  For formats that print **two pocket labels**, this is the “_distance between top lines_.”

![](https://github.com/ExLibrisGroup/SpineOMatic/blob/master/images/printlabels.jpg)

When printing a **batch** of labels to laser printer sheets, the **Label Height** and **Label Width** refer to one **entire pocket label set**. In this example, each **SL6** two-label set has a **Width** of 4” and a **Height** of 2.75”, marked with a dashed line in the illustration below.

![](https://github.com/ExLibrisGroup/SpineOMatic/blob/master/images/sl6labels.jpg)

There are 4 **Rows** and 2 **Columns** of labels;

There is a 0.5” **Gap Width** between labels in each row, and a 0.0” **Gap Height** between labels in each column.

On the **Batch print** panel, these are the settings that you would enter:
![](https://github.com/ExLibrisGroup/SpineOMatic/blob/master/images/margins.png)

Set the Top and Left Margins to begin printing in the
Upper left corner of the first label, and set Orientation
to Portrait. Use **Preview/Print** to verify the setup, and
print the labels.

**User-defined Pocket Labels**

If the elements displayed by the standard OCLC formats do not suit your needs, you can create a user-defined pocket label that can include up to four elements from the item XML file, and space them however you like.

In this example, a custom label has been selected that displays library name, call number, author and title. A single pocket label has been specified. Spacing is determined by the minimum and maximum number of lines that you specify for each element.

![](https://github.com/ExLibrisGroup/SpineOMatic/blob/master/images/udef.png)

The number of pocket labels can be **1** or **2**, set by clicking the up/down counter. The number of lines of text created by each element is controlled by the “**min**” and “**max**” values. Note that for any format that prints two pocket labels, you must specify the “Distance between top lines” so that the second label begins printing at the top of the second label on the form.

**Minimums:** A minimum can be zero, meaning that no element will be printed if the element value is blank. If there had been no author in the **<author>** XML field shown above, the title would have printed directly under the call number. If the minimum is larger than the actual number of lines in the element, extra blank lines would be added to equal the minimum. A minimum of 1 means that one blank line will be displayed if the XML field is empty.

**Maximums:** The maximum number of lines must not be zero, and it must be greater than or equal to the minimum for that element. In the example above, no matter how many lines of text are in the title element, no more than two lines will be printed.
### Tweak and Test

![](https://github.com/ExLibrisGroup/SpineOMatic/blob/master/images/tt2.png)

If you use SpineOMatic parsing, you can customize the parsing behavior for several different types of call numbers, including **LC**, **LC Children’s Literature and NLM**, **Dewey**, **SuDoc** and **Other**.

Each XML file retrieved from Alma has a **<call_number_type>** element. This “type” is used to determine the parsing routine that will be used to create the spine label.

You can specify the parsing routine that will handle each call number type. In the example above, the **LC/Child. Lit./NLM** routine will handle call number types **0** and **2**. Each parser allows you to enter one or more type codes in a comma-delimited list to specify which parser will handle the code(s).

In addition, if the **<call_number_type>** in the XML record is blank, you can convert it to any single code from **0** through **8**. In the example above, blank codes will be converted to type **0**.

Once you’ve specified the parser that will handle your call number type, you can “tweak” the parsing behavior by selecting the various options that produce a line break before or after certain parts of the call number.

**Test Parsing**

In the **Test Parsing** window, you can enter your own **call number** and **type**, or you can select one of several different types from a drop-down list. In the example above, an LC call number has been selected from the drop-down list. (The bracketed class types that follow the call numbers, such as “[LC]” or “[Dewey]”, are used in the dropdown examples only, and should not be typed if you enter your own call number.)

When you enter a call number type, the option panel will change to match the type of call number you’ve specified. In this case, the **LC/LC Child. Lit/NLM** parser has been selected. Click the “**test**” button to see how the sample call number will be parsed. _As you click the panel’s radio buttons, the resulting spine label will change automatically. This makes is easy to see instantly how the various options change the parsing behavior._

In the example above, a line break will occur before the numeric portion of the class number. There is no break before the decimal, but there is a break before the cutter. Each space in the cutter will cause a line break. _Note: In v. 6.11, a break “…after decimal” option has been added, and incorrect behavior of the “Break before decimal” option has been corrected._

Call numbers may sometimes contain odd characters that may have once had meaning in legacy cataloging systems but which are no longer appropriate. In this example, an unusual character (a semicolon) appears in the cutter. When creating the spine label, we want the semicolon to produce a line break, and then we want to remove the semicolon character. Putting the semicolon in the yellow box, selecting one of the Break options, and checking the “Remove characters(s) from call number” box fixes the semicolon problem. Any number of characters or phrases can be entered in the box by pressing Enter after each one.

**Dewey Parsing**

Dewey decimal numbers can be formatted with the following options:

![](https://github.com/ExLibrisGroup/SpineOMatic/blob/master/images/dewey.png)

![](https://github.com/ExLibrisGroup/SpineOMatic/blob/master/images/dewey1.png) Using the settings above, call number **658.9945 C245 2010/2** will be parsed as shown at the left. The class number breaks before the decimal. A line break occurs after the slash ( / ) because the slash character has been added to the “Other” break list, and the “break after character(s)” option has been selected. You can add or remove characters or phrases from this list to suit your needs.

Call number **658.994 C245 2008 v. 4 pt. 2** will be parsed as shown at the right. ![](https://github.com/ExLibrisGroup/SpineOMatic/blob/master/images/dewey2.png) Note that while “Break on spaces” in the cutter has been selected, the space inside the elements “**v. 4**” and “**pt. 2**” did not break. In general, spaces cause a break when they separate elements, while they are preserved if SpineOMatic thinks they are part of a single element.

**Class Number Display Options**

To accommodate the different ways in which libraries format Dewey spine labels, SpineOMatic provides some flexibility in breaking the class number and grouping the class digits.

The **Digits per Line** option lets you to print long Dewey class numbers in fixed-length groups.

![](https://github.com/ExLibrisGroup/SpineOMatic/blob/master/images/dpl.png)

In this example, the long class number 388.1446392 has been broken into 3-digit segments to improve readability on the spine label. Enter a number between 2 and 7 in the “digits per line grouping” box to group the class digits accordingly. Note that this grouping applies only to digits that follow the decimal point, and that the **Class:** _break after decimal_ option must be selected. To turn off the feature, uncheck the “digits per line grouping” checkbox.

The **No break until after dec. digit** option does not break on the decimal point, but it does allow you to break the class number if the number of decimal digits exceeds a certain value.

![](https://github.com/ExLibrisGroup/SpineOMatic/blob/master/images/nobreak.png)

In example above, the “**No break**” option has been selected so that the call number will not break on the decimal point. But because the “**until after dec. digit**” option has been checked, the call number will break if there are more than (in this example) **4** decimal digits in the call number. The value entered can range from 2 through 7. Any remaining digits are printed on the next line.

**SuDoc Parsing**

![](https://github.com/ExLibrisGroup/SpineOMatic/blob/master/images/sudoc.png)

This example demonstrates how a SuDoc number might be parsed for labels printed in Portrait mode, where horizontal space on the label is at a premium.

In the example below, the settings are more suited to labels printed in Landscape orientation. The colon break has also been changed from “after” to “before,” placing the colon at the start of the second line, rather than at the end of the first.

![](https://github.com/ExLibrisGroup/SpineOMatic/blob/master/images/sudoc2.png)

An “other” box allows you to break the call number before or after arbitrary characters or strings of characters, as well as having the option to remove those characters entirely.

**Other Parsing Scheme**

![](https://github.com/ExLibrisGroup/SpineOMatic/blob/master/images/other.png)
Other cataloging schemes unique to specific libraries and collections may be handled by the “Other” parsing routine. In this example, you have specified that an item returning a **<call_number_type>** of **4**, **7** or **8** in the XML record will use the Other parsing scheme. In the example below, a DVD collection has elements of the call number separated by spaces. Selecting the “Break on all” option for **Spaces** formats the spine label as shown below.

You may break on other characters or words by placing them in the Other break list box.

The control offered by this parsing routine is limited. If you have special requirements, let me know and I may be able to add functionality to accommodate your unique scheme.

**Holdings Parser**

The way the holdings statement in the **<issue_level_description>** field is parsed can also be changed. If you use Ex Libris’ parsed holdings field (**<parsed_issue_level_description>)**, the SpineOMatic Holdings parser will not be used **unless** the Ex Libris parsed holdings are not in the item’s XML. In that case, SpineOMatic will parse the **<issue_level_description>** field instead.

![](https://github.com/ExLibrisGroup/SpineOMatic/blob/master/images/holdings.png)

The default parsing behavior is shown above, which breaks on open parentheses if the holdings statement is too long to fit on the label. It also breaks on a colon, which is hidden on the label unless the colon occurs inside the parentheses.

The parser can also break on spaces between elements in the holdings statement. Some spaces are not “breakable.” In a holdings statement such as “**v. 104 no. 12014 Winter**”, the spaces between “**v.**” and “**104**”, and between “**no.**” and “**12014**” are not considered breakable, because they occur within elements. Spaces between “**v. 104**”, “**no. 12014**” and “**Winter**” are breakable. If the “**Break on spaces between elements**” box is checked, each of these elements appears on a separate line.

You can also break the holdings statement before or after any character or phrase, and optionally remove elements from the holdings display by entering the characters or phrases, one per line, in the yellow text box.

_Note that “Test parsing” works for call numbers only. To test the holdings parser, you will need to call up an actual item to see how the holdings statement will be parsed._

To allow more flexibility in the way holdings are parsed, a tilde (~) can ensure that leading or trailing spaces are included when SpineOMatic is determining where a break occurs. For example, in the (fictitious) holdings statement “Media: DVD”, you might want Media to appear on one line and DVD to appear on the following line. This is accomplished by typing the word “Media:” in the Holdings break list, and selecting a break “after character(s):”

![](https://github.com/ExLibrisGroup/SpineOMatic/blob/master/images/holdings2.png)

SpineOMatic breaks after the word “Media:,” but the space between “Media:” and “DVD” appears in front of “DVD.” By adding a tilde (“Media:~”), the space is considered part of the word “Media “, and “DVD” appears without a leading space:

![](https://github.com/ExLibrisGroup/SpineOMatic/blob/master/images/holdings3.png)

## Label Prefixes Panel
The combination of **<library_name>** and **<library_location>** specify where a book is shelved. Items that are not shelved in the general stacks area may require a **Label Prefix** to appear above the spine label to indicate the collection name or shelving location.

The **Label Prefix table** allows SpineOMatic to tell when an item in Alma requires additional text above the call number to identify the item as being shelved in **Reference, Media, Oversize** or other special location.

A master table may be kept on your server to ensure that all workstations are using the same table. This is useful when changes need to be made, and all workstations need to obtain an up-to-date copy of the file. If you choose to do so, you can provide a URL to your own directory (such as "http://myserver.xxx.edu/somefolder") in the “**Use system file, URL:**” box below. When SpineOMatic starts, the server is contacted and the "**aboveLabel.txt**" file in that directory is downloaded to the workstation. You can also download the file at any time by clicking the “Download” button.

![](https://github.com/ExLibrisGroup/SpineOMatic/blob/master/images/labelprefixpanel.png)

Alternatively, you can use a **local file** that is kept and maintained on each PC that performs labeling. The local file is named “**myLabelText.txt**”. When you select the **Use local file** option an editor appears that allows you to add, change and delete entries into your local table. When creating an entry, the library name must be followed by a plus sign (+). The library location name must follow. _(The text found in the **<library_name>** and **<library_location>** elements must be spelled exactly as they appear in the Alma XML file.)_ The location must be followed by an equal sign (=), and then the label text that is to appear above the spine label follows. A **semicolon** in the label text will produce a line break in the label.

For example, if a book was in the **O’Neill** library and shelved in
the “**System’s Office Reference**” location, it would be necessary
for the shelf label to display “**SYS REF**” above the call number.
If this entry was in the **Label Prefix** table:

**O’Neill+System’s Office Reference=SYS.;REF.**

the shelf label created would appear like this:

`SYS.`
`REF.`
`QA`
`76.73`
`.S67`
`K55`
`2001`

Note that the semicolon in **SYS;REF** produced a line break in the label.
### Creating the Label Prefix Table
_**When the “Use system file” option is selected, users cannot edit the table at their workstations. The editing buttons and input box are not displayed.**_

* When building the table you can **create new entries** by typing them in the yellow input box. Make sure the values are separated by + and =. Click the Add button to add the new entry to the table. (The entries are always displayed in alphabetical order.)
* To **change an existing entry**, double click the entry. It will be moved into the yellow input box, where you can make changes. Click the Change button to replace the original entry.
* To **delete an entry**, double click the offending entry and click the Delete button.

Be sure to click the **Save Changes** button when you’re done. This writes the updated **myLabelText.txt** file to your workstation.

Once the “**myLabelText.txt**” file has been created, you can copy it to other SpineOMatic workstations. It must be placed in SpineOMatic’s installation directory (usually “C:\spine”).
### Putting The Label Prefix File on a Server
Instead of distributing the file to all users individually, once you have created your **myLabelText.txt** file you can place it in a Web directory. The advantage is that each time a user starts SpineOMatic the current file will be downloaded to their workstation automatically.

**When the file is placed on the Web, it must be renamed to “aboveLabel.txt”.** The text box labeled “**Use system file, URL:**” must be filled in with a valid _http://_ address that points to the web directory containing the “**aboveLabel.txt**” file.
## Current XML Panel
The Current XML panel displays the Alma item XML file that was last downloaded. This is useful for debugging, or in determining which data elements are available for use in SpineOMatic.

![](https://github.com/ExLibrisGroup/SpineOMatic/blob/master/images/currentxml3.png)

This panel also displays SpineOMatic’s settings. Immediately after startup, or whenever the Settings: “**Load**” button is clicked, the XML display changes to show the settings file. If a barcode number is retrieved from Alma, the display changes to the Alma item XML record.

The panel above shows the current XML of an item retrieved from Alma using call number **39031028212702**. A spine label has been created, and the label prefix “SYS.;REF.” has been added to the label.
### Copy to Clipboard
The XML text visible in the panel can be copied to the Windows clipboard by clicking the “Copy XML to clipboard” link. After copying, you can go to any Windows text processing or E-Mail program and paste in the XML text by right-clicking and selecting “paste.” If you click the “Include settings” box, the text in the “settings.som” file will be appended to the XML text during the copy. These functions are handy for troubleshooting SpineOMatic problems that may be related to the incoming XML data or to settings issues.
## Alma Access Panel
To get the XML label file, a barcode number must be sent to Alma via the _Ex Libris Label Printing Web Service_. SpineOMatic provides two ways to contact this service: with a **Java desktop** application that is loaded and run on the individual workstation, or a **java servlet** installed on a server that all workstations can use. _Only the desktop application is included with SpineOMatic. Those wishing to use the java servlet method can contact me directly for the code._

In the **Alma Access** panel, make sure the "**Use Desktop Java App**" option is selected. You must also fill in the **User Name** and **Password** of an account that is authorized in Alma to retrieve items from the Label Printing Web Service. You must create this account, if one does not already exist, and assign it the roles of “API Label Printing Read” and “API Resource Management Read.” Ex Libris provides the **Alma URL** and your **Institution Code**.

![](https://github.com/ExLibrisGroup/SpineOMatic/blob/master/images/almaaccess.png)

These credentials will be used to contact the Ex Libris server and return an Alma item XML file for the requested barcode number. The XML file will be dropped into SpineOMatic’s installation folder, but it will be deleted immediately after it arrives.

When you update SpineOMatic to a new version, any updates to the Java apps will be downloaded automatically.
### Diagnosing Authentication or Connection Problems
Java must be installed on each workstation, and SpineOMatic must be able to access it in order to retrieve the Alma files. Click the “Check for Java” button to ensure that Java is working on your computer.

You should see a message confirming that Java is working, along with the java version that is currently installed on your computer.

If SpineOMatic cannot find or access java, a message will appear indicating that there is a problem.
### Web Credential Problems
If the Web Service Credentials are not correct, no XML file will be returned from Alma, but the **Current XML** panel will display a detailed error message. SpineOMatic will also display some identifiable errors in the Output Box. These include:

“**Can't connect to Alma -- Java: credentials unauthorized**.” This means that the User Name, Password, or Institution Code are incorrect. Correct the settings, and click “**Save**” to save the credentials.

“**Can't connect to Alma -- Java: Check Alma URL.**” This means that the Ex Libris Alma URL is incorrect, or network access is not available. Correct the URL, if necessary, and click “Save” to save the URL
## Reports Panel
_These beta-version reports are very rudimentary, and serve primarily to put data collection functionality in place that will be expanded in a production release._

The Reports panel allows you to run some basic activity reports for the labeling done on an individual workstation. SpineOMatic keeps an activity log in the installation directory (typically “C:\spine”) called “**activity_log.txt**,” which it uses to create the reports. It is recommended that you check “Require username” in the **Call Number Format** panel to ensure that individual users can be reflected in the detailed reports.

![](https://github.com/ExLibrisGroup/SpineOMatic/blob/master/images/reports1.png)

In the sample report above, a date range has been specified and report by shelving location has been selected. The report has been sorted by count, with the highest number displaying first. Because the “Include scanned and printed” box has been checked, any label that was actually printed, or any barcode that was scanned but not printed are included in the report. To ignore barcodes that have merely been scanned, uncheck this box. The “Station” name, Library Systems, is part of the report header.

In the report below, a detailed report by Date and Time has been selected. Only labels that were actually printed (not merely scanned) are included. The report has been filtered by the word “O’Neill,” so only records containing that word are included. **(This match is case-sensitive.)**

To print reports, click the “Copy to clipboard” link, open any Windows program (such as Word, etc.), paste in the text, and print.

![](https://github.com/ExLibrisGroup/SpineOMatic/blob/master/images/reports2.png)

The “**activity_log.txt**” file that contains all activity data is a tab delimited file that you can read into Excel, and create new reports, charges and graphs, etc.

The tab delimited file contains the following information:

Field# Value
1 Date in yyyymmdd format
2 Time in HHmmss format (24 hr. time)
3 Station Name
4 User ID
5 Barcode number
6 Parser in use – ExL = Ex Libris; SoM = SpineOMatic
7 Call Number Type (from Alma XML) (space or 0 – 8), or dash(-) if error was returned
8 Result: OK if Alma XML file was returned; otherwise “Bad barcode” or “Bad credentials”, depending on the reason nothing was returned
9 Library Name
10 Shelving location
11 S if barcode was scanned only; P if spine label was printed


