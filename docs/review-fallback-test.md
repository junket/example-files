# Invalid samples

The `invalid/` folder holds four deliberately malformed sample files for testing parser error handling: a JSON file with a trailing comma and a `//` comment, an XML file with mismatched tags, a YAML file with a missing colon, and a `.dna` file holding garbage text instead of sequence data. Only the JSON, XML and `.dna` files actually fail to parse; the YAML file's indented `age 30` folds into the previous value, so a parser loads it without error as `{'name': 'Alice age 30'}`.
