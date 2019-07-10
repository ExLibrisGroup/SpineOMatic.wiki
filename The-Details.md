## User Interface
When SpineOMatic starts, the **User Interface** is displayed. The features presented are those that are required to perform the basic tasks of scanning bar code labels and printing the resulting spine labels. Many other options and settings are available. These are detailed in **Setup Options** (below).

SpineOMatic assumes that an item’s barcode number has been entered into Alma early stage in the cataloging process, and that a barcode label with that number has been applied to the item.

A **Station Name** and an optional **User**: ID for data for Activity Reports.

**Auto Print** immediately sends the label to the printer once a spine label has been generated. **Review** allows the user to inspect the label and make corrections (if needed) before clicking “Send to desktop printer.” (**Auto Print** becomes **Auto Add** if batch processing is selected.)

Library **name** and item **title** are displayed.

“R” when using RESTful API access; “J” for (deprecated) Java access.

The **Scan** button clears the input box, if necessary. The box clears automatically when a label is sent to the printer.

Barcode numbers can be typed, scanned, or dragged into the **Input Box**. The Enter key must be pressed after typing. Scanners can add the “Enter” code automatically, so no manual key press is required.

You can have SpineOMatic parse the call number and holdings, or select the parsing supplied by Ex Libris.

The call number is parsed into the **Output Box**, and may be manually edited. The label prefix “SYS. REF.” has been added automatically to the top of the label by the **Label Prefix** feature.

If **Review** is selected, click the print button or use keyboard shortcut **CTRL p** to send the label to the printer (or to a batch, if batch processing is selected). The Output Box then clears and the Input Box is readied to receive the next barcode number.

Print from 1 to 99 copies of the label.

Click the arrowhead to recall the last five barcode numbers that have been scanned. Double click a number to reload it into the Input Box. Then press Enter to create the label.
## Setup Options
The user interface shown above can be expanded to reveal the **setup** panels, where all the other features of SpineOMatic are accessed and configured. Click the **blue left/right arrowhead** or use the keyboard shortcut **CTRL a** to reveal or hide the setup panels.
### Station Name
Enter a brief name in the “**Station:**” box that will uniquely identify this workstation in future Activity Reports.
### Require username
Checking this box forces the user to enter a brief name or number in the “User:” box in the upper right of the User Interface. The Output Box instructs the user to enter their name or ID, and to press the Enter key. The User ID must be eight characters or less.

If no name is entered, the user will not be able to scan or print labels. Names are converted to upper case to ensure consistency from one session to the next. If “Require username” is not checked, the name “[none]” will be assigned in order to provide a default name in the activity log. “User: [none]” will display in the User Interface.

The multi-print option allows you to print from 1 to 99 copies of each label. Click the up/down arrows to increase or decrease the number of labels printed. If more than 1 is selected, the box turns red to alert you that more than one label is being printed.
### Enable Temp Barcode Creation
When this box is checked, a “temp>” feature appears on the User Interface. Clicking “temp>” generates a dummy barcode number that can be dragged to Alma and assigned to an item that does not have a permanent barcode number. Once assigned, the “temp” number can be dragged into the Input Box to retrieve the item from Alma.
### Show Tips
If the Show Tips box is checked, hovering the mouse pointer over most labels and text boxes anywhere on the user interface will pop up a brief description of the item under the pointer.
### About
Click “About” to view the copyright statement, contact information, and the latest version of this user’s manual. The manual is a Microsoft Word .doc file that will be downloaded into SpineOMatic’s installation directory (usually “C:\spine”). If MS Word is installed on the workstation, the document will open and display automatically.
Clicking the “View License Agreement” button opens the text of the agreement in Notepad on your computer.
## Setup Panels
Click a panel name (**Print Setup**, **Call Number Format**, **Label Prefixes**, **Current XML**, **Alma Access**, or **Reports**) to access the features of that panel.
### Print Setup Panel
This panel allows you to specify the type of printer, the font and font size, orientation, and margins to be used for printing labels.

**Label Maximums**

You can specify the maximum number of lines allowed per label, and the maximum number of characters allowed per line. If the typical 1” x 1.5” spine labels are being printed, only seven or eight lines will fit vertically on the label, and eight or nine characters will fit across (depending on the print font and size). Enter those values in the Lines/label and Chars/line boxes. If these values are exceeded when a label is rendered in the Output Box, a warning message will appear. The label can then be manually corrected, if necessary. When creating large custom labels, these values must be adjusted to accommodate the longer lines.

**Printer Type**

Select the printer type, either **Single label desktop**, **Batch print**, or **FTP Label Printer**.

**Printer type: Single Label Desktop**

This setting is generally used for dedicated thermal, ink jet or dot matrix label printers that are directly connected to the workstation.

See the kinds of labels that are being printed.

Click “…” to view and select any printer or font installed on the workstation.

Specify the positions on the label where printing will start, in inches or centimeters.

Select portrait or landscape orientation.

Set maximum number of characters & lines allowed for the labels.

Use a Windows batch file to process the label.

The label format (from the Call Number Format panel) is shown on the Print Setup panel. In this example, the “Spine” label format is in effect. Other options include “Custom,” “Custom Flag Slips,” or “Pocket Labels.”

Values for margins are in inches, and decimal fractions are permitted. In the example above, the top margin will be 1/10th of an inch below the physical top of the label, and the left margin will be indented 1/10th inch. The line spacing is set to separate each vertical line by 2/10th inch.

**SpineOMatic assumes that the Windows print drivers for the various desktop printers have been configured via the Windows Control Panel to work with spine label stock, that label dimensions have been set, and so on. Windows printer defaults and print preferences settings are not set or changed by SpineOMatic.**

**Note also that if Windows print driver settings are changed while SpineOMatic is running, you must close and restart SpineOMatic for it to pick up the new driver settings.**

**Printer type: Batch Print**

This option should be selected when a laser printer is being used to print a batch of spine labels on multi-label sheets. In this example the printer selected is a networked laser printer. The top and left margin settings apply to the overall printed page, and can be adjusted to offset the printed array of labels left or right and up or down so that the printing aligns correctly over the labels on the sheet. Line spacing applies to all labels.

The "Rows" and "Columns" must be set to match the arrangement of the labels on the laser printer paper. In this example there are 8 vertical columns and 5 horizontal rows. Each label is 1.0 inches wide, with no horizontal gap (0.0) between them. The labels are 2.0 inches high, again with no vertical gap separating them.

As spine labels are created they are stored in one of three batches. The batch number can be selected by clicking the up/down arrows until the number 1, 2 or 3 appears in the **Batch#** box. Any entries that are already in the selected batch appear in the display window, and the number of entries is shown alongside. (In the display window, a line of equal signs (=======) separates each label.)

_Labels are printed with the margins, orientation, and other settings that are in effect at the time of printing, and not the settings that were in effect when the labels were added to the batch._

Batches are not cleared when SpineOMatic closes, so batches can be accumulated over multiple scanning sessions. A batch can be cleared by selecting it and then clicking the “clear batch” button. If you verify the action, the batch will be erased.

As each barcode number is scanned it is stored in the selected batch (if **Auto Add** has been selected), or it will be sent to the selected batch when the button (“**Add to batch #3**”) is clicked. The number shown on the button always matches the batch number that has been selected in the setup panel. To print the batch of labels, click the **Preview/Print** button. A preview of the print job will appear in a separate window:

The preview can be displayed in single- or multi-page views, and magnified to verify proper alignment on the page. If adjustments need to be made to the spacing, rows or columns, click the **Close** button, change the settings, and Preview/Print again. **To print**, click the printer icon in the upper left corner of the Preview window.

The “**Start printing on label sheet at:**” option allows you to print to a sheet of labels that has been partially used. Specify the row and column of the first available label and batch printing will begin at that label.

**Printer type: FTP Label Printer**

This method of printing is described in the Appendix at the end of this report. _It’s unlikely that this method would be widely used in other libraries, but it was required because our CAB industrial label printer model did not have a USB port and Windows print driver._

**The “viados.bat” Option**

Printing to legacy dot-matrix tractor-feed printers can sometimes be a challenge with Windows. To provide a possible solution, SpineOMatic can send the label text to a DOS-style batch file that you create. Batch commands can access LPT and COM ports or networked printers, create and store files, run VBScript programs, or anything else that can be done at the Window CMD> prompt. Use of this option will require expertise in creating batch files. See the Appendix for complete details.

**Multi-label Printing**

When printing multiple copies of a label to the Desktop printer, a counter shows how many labels have been sent to the print queue. You can click the “Stop Printing” button to prevent more labels from being sent to the queue. (Note that labels are sent to the queue much faster than they are physically printed.)

When sending multiple labels via Batch or FTP printing, there is no option to stop. But when more than 5 copies are specified a warning box pops up to confirm that you want to proceed with printing.
### Call Number Format Panel
This panel allows you to select the type of label to be created, and the fields in the item XML file that will used to create it.

**Label Type: Spine**

Selecting the “Spine” option will create a book spine label. You may have SpineOMatic parse the call number, taken from the "**<call_number>**" element in the XML file, or you can select Ex Libris's parsing obtained from the "**<parsed_call_number>**" elements. You may also include **holdings information** on the label, taken from either the "**<issue_level_description>**", or from Ex Libris’ **<parsed_issue_level_description>**. Any other field from the Alma XML file can be included at the end of the spine label, such as **<copy_id>** or **<library_name>**.

A few parsing examples are shown below:

**QA76.73 .J38 H674 2006** **QE351 .E35 v.8:no.2(2012:Apr.)** **QD251 .R62 v. 4 pt. K**

**Label type: Custom**

Two different user-defined custom labels can be created and stored in SpineOMatic. One type appears when the “Flag slips” option is checked, and another type appears when it is unchecked. Custom labels may be constructed using any elements from the XML file (along with a special element called **<current_date>** that contains the current date).

When the **Custom** label type is selected, no parsing is performed for the call number and holdings elements, unless you explicitly use formatting characters (see below). The data elements specified in the selection box are printed as they appear in the XML file. Each element is printed on a separate line.

To create this label, Print type was set to Single Label Desktop, Chars/line was set to 40, and orientation was set to Landscape.

