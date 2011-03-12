Using CsvHelper is really easy. It's default settings are setup for the most common scenarios.

h2. Reading

Actors.csv
    Id,FirstName,LastName
    1,Arnold,Schwarzenegger
    2,Matt,Damon
    3,Christian,Bale

var reader = new CsvReader( File.OpenRead( "Actors.csv" ) );

h2. Writing