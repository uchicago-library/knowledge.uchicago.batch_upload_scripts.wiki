## Requirements for input data

Every item that you want to add to Knowledge@UChicago must be constructed like the following

```text/plain
[item]/
    [item]_DATA.xml
    ([item]?)
```

[item] = the filename of the item you want to add to Knowledge@UChicage. So, if the filename is Reticulated_dna__Doe_Jane_1984.pdf than Reticulated_dna_Doe_Jane should be substituted for [item].

If there are any extra files that needed to be added create a sub-directory in the [item] directory and put all extra files in that sub-directory

the [item]_DATA.xml is the descriptive metadata that came with the item. It must be XML and must be completely defined in the extraction and crosswalk JSON files.