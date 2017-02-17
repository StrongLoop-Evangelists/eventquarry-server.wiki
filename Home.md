Welcome to the eventquarry-server wiki!

Google Sheets API:

https://developers.google.com/sheets/api/guides/values

To Parse this Conferences doc:

https://docs.google.com/spreadsheets/d/1WYQ0bi8c6OLGx9ZPgUHhGG3x7unIPz1XpODj7OrHPDE/edit#gid=552525635

In the URL you see the spreadsheetid (1WYQ0bi8c6OLGx9ZPgUHhGG3x7unIPz1XpODj7OrHPDE) and the sheetid (552525635).

You also need an API KEY:

https://developers.google.com/sheets/api/guides/authorizing#APIKey

Enable the Sheets API, and you're good to go:

curl -X GET "https://sheets.googleapis.com/v4/spreadsheets/1WYQ0bi8c6OLGx9ZPgUHhGG3x7unIPz1XpODj7OrHPDE/values/'2017'!A4:A9?key=&lt;apikey&gt;"


Ionic Conference App

https://github.com/driftyco/ionic-conference-app