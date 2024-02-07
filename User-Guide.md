# Getting Started
So, you've got your server and database setup, let's get started!

### First Time Load
* Clicking this button will populate all tables in SQL Database. 
* It only works the first time you click it
     * Once the database has been loaded, the button will be disabled upon loading the page.
### Games
* Clicking Games will post all games that have been played or are currently in progress. 
* If the values of the record in the database do not match the values of the fields found at the endpoint, the db record will be updated with current values from the latest hit of the endpoint.

### Play by Play
* Clicking Play by Play will post the play by play data for each game that has been played or is in progress. 
* If the number of rows or "actions" for each respective game in the PlayByPlay table don't match the number of elements found at the endpoint, any new actions will be posted to the table.
### Box Score
* Clicking Box Score will post all Team and Player box scores. 
* Updating is currently a work in progress
### Playoff Picture
* Clicking Playoff Picture will post the current playoff picture, as well as the playoff bracket.
* If the picture or bracket has changed, or if a team has registered another win or loss, the tables will update.
* If the playoffs have not started, the Playoff Brackets table will contain mostly null records.