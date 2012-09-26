If you need a custom TypeConverter or want more control over the type conversion, you can write your own converter. Everything you need is inheriting your class from TypeConverter-class, which can be found in the System.ComponentModel namespace (see http://msdn.microsoft.com/en-en/library/92580th5.aspx).

These are the steps to perform:

1. Import the System.ComponentModel namespace
2. Inherit your class from Typeconverter
3. Implement the 4 methods CanConvertForm, CanConvertTo, ConvertFrom and ConvertTo

It's pretty easy, as you see in the example:

    using System;
    using System.ComponentModel;

    public class DateConverter : TypeConverter
    {

      public override bool CanConvertFrom(ITypeDescriptorContext context, Type sourceType)
      {
        return sourceType == typeof(string);
      }

      public override bool CanConvertTo(ITypeDescriptorContext context, Type destinationType)
      {
        return destinationType == typeof(System.DateTime);
      }

      public override object ConvertFrom(ITypeDescriptorContext context, System.Globalization.CultureInfo culture, object value)
      {
        DateTime newDate = default(System.DateTime);
        DateTime.TryParse(((string)value).Replace("s", ""), out newDate);
        return newDate;
      }

      public override object ConvertTo(ITypeDescriptorContext context, System.Globalization.CultureInfo culture, object value, Type destinationType)
      {
        DateTime oldDate = (System.DateTime)value;
        return oldDate.ToString();
      }
    }

The class transforms a string like "12.06.2012 s10:12:34" (it's the dd.mm.yyyy format) into a DateTime object by eliminating the "s" before parsing the string. Don't ask why, only one word: legacy... :-)

In version 1.4 of CsvHelper the culture and context variable are both null. If need access to the current culture, you have to insert the line
`culture = System.Globalization.CultureInfo.CurrentCulture;`
into the ConvertFrom and/or ConvertTo method.

Christian - half.evil