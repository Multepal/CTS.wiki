Metadata files catalogue the necessary information for the given level.

For our edition, there are two metadata files to consider. The first is the `textgroup` metadata file, and the second is the `work` metadata file. All metadata files are stored in the folder that they describe, and are named `__cts__.xml`

1. The `textgroup` metadata file 

The root element of the textgroup metadata file is the `<ti:textgroup>` element. The necessary attributes for this element are `xmlns:ti="http://chs.harvard.edu/xmlns/cts"` and `urn="urn:cts:mayaLit:lit0001"`. In essence, the first attribute is the XML namespace for CTS, and the second attribute is the CTS URN up to the textgroup subcomponent.

Within this element, it is necessary to provide the name of the textgroup in each of the languages used in the works. You can do this through the `<ti:groupname>` element, with a defined `xml:lang` attribute to the language used. As an example, here is the textgroup metadata file for the Ximenez edition.

```
<ti:textgroup xmlns:ti="http://chs.harvard.edu/xmlns/cts" urn="urn:cts:mayaLit:lit0001">
   <ti:groupname xml:lang="eng">Maya Literature</ti:groupname>
   <ti:groupname xml:lang="spa">Literatura maya</ti:groupname>
   <ti:groupname xml:lang="quc">Uch'ob'oj maya </ti:groupname>
</ti:textgroup>
```

