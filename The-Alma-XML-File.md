When you scan a barcode number for an item that’s in Alma, an XML file is sent back to your workstation. This file contains fields (library name, barcode number, title, author, call number, and many others) that can be used to create many kinds of labels. SpineOMatic knows how to create a standard spine label out of the box, but if you want to create your own labels, or add additional fields to the spine label (such as copy number, library name and the like) you’ll need to use the XML “**element names**.”

After you scan an item, you can view its XML file by clicking the Current XML tab:

The **element names** are the XML tags that are associated with a value. For example, **<call_number>** is the element name that refers to call number “QA76.73.S67 K55 2001”. The **<call_number_type>** is 0, which means that this is a Library of Congress call number.

There are several places in SpineOMatic where you are asked to specify “XML Sources.” You will use these element names in those instances. In this example, SpineOMatic is told to parse the **<call_number>** element, and to include holdings information from the **<issue_level_description>** element.

Many of these element names are used by default in SpineOMatic, and do not require you to type them in unless you want to change an XML source for some reason. Some, such as “**Include other value**” above, are optional, and you’ll have to enter an element name to use that feature.
