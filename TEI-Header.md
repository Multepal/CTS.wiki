[Back to Wiki Home](https://github.com/Multepal/CTS/wiki)

The TEI header provides the metadata for the work in question as well as the necessary information needed to extract unique passages.

The format for the TEI header used for this CTS text follows the TEI header of the Open Greek and Latin (OGL) team at UVa.

There are four main elements in the TEI header

1. File Description
2. Encoding Description
3. Profile Description

**File Description**

For the file description, our text notes the `<titleStmt>`, `<publication>`, `<sourceDesc>` elements. 

In the `<titleStmt>` element, we include the `<title>` of the original text under the name of the manuscript title given by Ximenez. For the `<author>` element, we provide both Ximenez, and the original K'iche' authors referenced in the text by their positions, e.g. `Nim Ch'okoj k'ut chuwach Kaweqib' (gran maestro de la palabra ante los Kaweq)`. Finally, for the `<respStmt>`, we provide the `<orgName>`, the name of the organization encoding the text (the Multepal team), and the names of those involved in encoding the text under the `<persName>` element.

**Encoding Description**

The `<encodingDesc>` element is essential for a text to be CTS-compliant. 

Next: [Main text](https://github.com/Multepal/CTS/wiki/Main-text)