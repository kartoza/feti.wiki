# Scraping Database

Scraping database is used for getting latest data from trusted website. 
1. http://ncap.careerhelp.org.za/, for getting campus and occupation
2. http://regqs.saqa.org.za/search.php, for getting courses.

Scraping Database can be done with
`make scraping`.
It will update database and save new record if it is not already in database.

There is also other command:
`make clean-scraping`.
It will delete all of current database for campus, course and occupation and getting new data. 

After scraping data is done, don't forget to `make updateindex`, for updating searching feature. ([for more info](https://github.com/kartoza/feti/wiki/Working-with-Haystack-and-ElasticSearch))