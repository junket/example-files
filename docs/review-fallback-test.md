# Invalid samples

The `invalid/` folder holds four deliberately malformed files for testing parser error handling: a JSON file with a trailing comma, an XML file with mismatched tags, a YAML file missing a colon, and a `.dna` file containing plain garbage text instead of sequence data.
Each file is tiny and self-describing, with an inline comment or message naming the defect it carries.
