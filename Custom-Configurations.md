# Custom Configurations Examples

## Custom Delimiter

Let's say you want to use a ; instead of a comma:

```C#
FileStream f = new FileStream(filePath, FileMode.Open);
StreamReader streamReader = new StreamReader(f);
/* A new configuration instance that you can change at will */
CsvConfiguration config = new CsvConfiguration(); 
config.Delimiter = ';';
/* Give it to your CsvReader */
CsvReader csvReader = new CsvReader(streamReader, config);
```
## Configuration Options
- __QuoteAllFields__ - _{boolean}_ - Set if all fields get wrapped in quotes or just the mandatory ones.
- __QuoteNoFields__ - _{boolean}_ - Set to enforce no fields get quoted.
- __HasHeaderRecord__ - _{boolean}_ - CSV file shall have a header record, default is true
- __IsStrictMode__ - _{boolean}_ - Enable strict reading, if an error occurs will throw exception.
- __Delimiter__ - _{string}_ - Set a field delimiter, default is ','
- __Quote__ - _{string}_ - Character to use for quoted fields, default is '"'
- __AllowComments__ - _{boolean}_ - Allow comment out lines 
- __BufferSize__ - _{int}_ - Size of buffer for reading/writing csv, default is 2048