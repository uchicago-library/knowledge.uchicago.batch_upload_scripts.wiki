An extraction configuration file is the instructions for how the saf generation CLI should locate the different metadata needed for the dublin_core.xml file for each item in a SimpleArchiveFormat directory.

The extraction configuration tells the saf generation CLI command how to find the metadata values needed to describe the object.

There are three categories of extraction configuration instructions

- singles is an extraction which derives the metadata value from a simple element in the original metadata
- multiples is an  extraction instruction which drives its metadata from a complex element in the original metadata. It needs the immediate parent element from which the metadata value should be derived and the simple elements inside that parent from which values can be found. It also must have a display_order instruction for how the value of the simple elements should be put down and the type of data (list or string) that the value extracted should be interpreted by the safgeneration tool.
- hardcoded is a value that you are defining explicitly in the extraction instruction

A particular extraction instruction might look like

```application/json
{
    "singles": {
        "title": {"base": "DISS_description/DISS_title"}
    },
    "multiples": {
        "author": {"base": "DISS_authorship/DISS_author[@type='primary']/DISS_name",
                   "tail": {"query": ["DISS_fname", "DISS_middle", "DISS_surname"],
                            "display_order": ["DISS_surname", "DISS_fname", "DISS_middle"],
                            "val_type": "string"
                           }
                  }
    },
    "hardcoded": {
        "publisher`": "University of Chicago"
    }
}
```

This will do the following:

- Extract the title value from the XPath exploration from root element to "DISS_description/DISS_title"
- Extract the author value by first finding the XPATH element to DISS\_authorship/DISS\_author[@type='primary']/DISS\_name then finding the simple elements inside that complex element DISS\_fname, DISS\_middle, and DISS\_surname then finally returning a string value such that the value of DISS\_surname is first followed by the value of DISS\_fname followed by DISS\_middle
- Create a metadata field called publisher with the value "University of Chicago"
