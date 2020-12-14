[Back to Wiki Home](https://github.com/Multepal/CTS/wiki)

The {_WORK_} component consists of four smaller components that organize the text data set by order of specificity: textgroup, work, version, and exemplar. Of these four, only textgroup is mandatory. For our editions of the _Popol Wuj_, we use all except exemplar. For textgroup, we chose `lit----` following our namespace (dashes are placeholders for numbers), such that each textgroup could represent a different region of Mesoamerica. For the _Popol Wuj_, we chose `pw----` for work naming. Finally, version is the name of the XML file that the edition itself is encoded in.

Thus, we are now adding the following to the URN:

`lit00001.pw0001.popolwuj-quc:`

Resulting in a URN of:

`urn:cts:mayaLit:lit0001.pw0001.popolwuj-quc:`

**Some things to note**
1) Each main component (e.g. URN base, {_NAMESPACE_}, {_WORK_}, etc.) is separated by a colon, but subcomponents within them are separated by `.` (e.g. `lit0001.pw0001.popolwuj-quc`)

Next: [The {_PASSSAGE_} component](https://github.com/Multepal/CTS/wiki/The-%7BPASSAGE%7D-component)

2) The current standard for the main URN (includes all components minus {_PASSAGE_}) is to leave a colon after the last subcomponent of {_WORK_}.
