## The Basic Workflow
* A barcode number for an item is scanned or typed into SpineOMatic’s input box.
* SpineOMatic sends the number to Alma to retrieve the item’s XML file.
* If Alma cannot be contacted, or if the item does not exist, an error message is displayed.
* If the item is found, the library name and title are displayed, and the call number is parsed into a vertical format suitable for printing on a spine label.
* If the item is in a special shelving location, a label prefix (“Media”, “Reference”, “OVERSIZE”, etc.) can be added automatically above the call number.
* The spine label can be reviewed and manually edited, if necessary, and sent to a selected printer with a button click. Or, labels can be sent automatically to the printer without manual intervention. Labels can also be stored in one of three batches for later printing.
## Printing Options
Spine labels can be sent to three types of printer:
* **Dedicated single-label desktop printers**, such as Zebra, DYMO, Smart Label Printers, or any other printing device that has a Windows print driver.
* **Laser printers using multi-label sheets**. As barcodes are entered, the resulting labels are stored in one of three separate batches. A batch can then be printed at a later time. The Print Preview option ensures that labels are correctly aligned before printing. You can use a partial sheet of labels by specifying the row and column position of the first available label on the sheet.
* **Ethernet-connected CAB A4+ (or similar) industrial label printer**, via FTP. _This specialized option is not likely to be used by many libraries, but it is available. See the Appendix for details._

Font type and size are selectable for all printing options. Dimensions and orientation of the
labels can be specified for both single labels, as well as for any number of rows and columns of
labels on multi-label laser printer sheets.
## The Alma XML file
When you scan a barcode number for an item that’s in Alma, an XML file is sent back to your workstation. This file contains fields (library name, barcode number, title, author, call number, and many others) that can be used to create many kinds of labels. SpineOMatic knows how to create a standard spine label out of the box, but if you want to create your own labels, or add additional fields to the spine label (such as copy number, library name and the like) you’ll need to use the XML “**element names**.”

After you scan an item, you can view its XML file by clicking the Current XML tab:

The **element names** are the XML tags that are associated with a value. For example, **<call_number>** is the element name that refers to call number “QA76.73.S67 K55 2001”. The **<call_number_type>** is 0, which means that this is a Library of Congress call number.

There are several places in SpineOMatic where you are asked to specify “XML Sources.” You will use these element names in those instances. In this example, SpineOMatic is told to parse the **<call_number>** element, and to include holdings information from the **<issue_level_description>** element.

Many of these element names are used by default in SpineOMatic, and do not require you to type them in unless you want to change an XML source for some reason. Some, such as “**Include other value**” above, are optional, and you’ll have to enter an element name to use that feature.

