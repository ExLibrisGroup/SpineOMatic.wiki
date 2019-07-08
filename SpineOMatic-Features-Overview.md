## Call Number and Holdings Parsing
You can use either Ex Libris’ spine label parsing, or you can let SpineOMatic parse the labels for you. SpineOMatic’s parsers can format spine labels for:
* Library of Congress and LC Children’s Literature
* Dewey Decimal
* National Library of Medicine (NLM)
* Superintendent of Documents (SuDoc)
* Other (user-defined) schemes
When you use SpineOMatic’s parsers, the “**Tweak and Test**” panels let you customize parsing behavior and to quickly test how different types of call numbers will parse. **Tweak and Test** also lets you change the way SpineOMatic parses Holdings, usually found in the **<issue_level_description>** XML element.

You can optionally add holdings information (from the **<issue_level_decription>** field) to the spine label, and add any other value in the Alma Item XML file (such as “**<copy_id>**”, “**<library_name>**”), or even a string of free text.
## Using Ex Libris’ Parsed Holdings
Ex Libris has added a parsed holdings statement to the item’s XML file. You can select it by using the element name “**<parsed_issue_level_description>**” in the “Include holdings” box.

When you select **<parsed_issue_level_description>**, SpineOMatic’s Tweak & Test Holdings feature will not be used. If you request Ex Libris’ parsed holdings but they are not present in the XML record, SpineOMatic will attempt to parse the **<issue_level_description>** textual holdings instead, and indicate which holdings were actually used on the User Interface.
