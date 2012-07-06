# Custom Configurations Examples

## Custom Delimiter

Let's say you want to use a ; instead of a comma:

    FileStream f = new FileStream(filePath, FileMode.Open);
    StreamReader streamReader = new StreamReader(f);
    /* A new configuration instance that you can change at will */
    CsvConfiguration config = new CsvConfiguration(); 
    config.Delimiter = ';';
    /* Give it to your CsvReader */
    CsvReader csvReader = new CsvReader(streamReader, config);