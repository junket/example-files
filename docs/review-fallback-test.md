# Invalid samples

The `invalid/` folder holds four deliberately malformed files for testing parser error handling: a JSON file with a trailing comma (and a `//` comment, which JSON also forbids), an XML file with mismatched tags, a YAML file intended to be invalid, and a `.dna` file containing plain garbage text instead of sequence data. Only three of the four actually fail to parse: the YAML file's missing colon makes `age 30` fold into the previous value, so a parser loads it without error as `{'name': 'Alice age 30'}`.
Each file is tiny and self-describing, with an inline comment or message naming the defect it carries.
