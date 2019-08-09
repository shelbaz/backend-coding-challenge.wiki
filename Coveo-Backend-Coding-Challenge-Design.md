## Summary 
This was my implementation of the Coveo Backend Coding Challenge. The main goal was to create this API as if it were to be maintained and built upon in the future. This means organization, documentation, and ease of understandability are highly regarded. These are the technologies I used.

NodeJS — For writing Javascript server-side applications <br>
Express — A NodeJS framework <br>
PostgreSQL — An open source object-relational database <br>
Sequelize — An ORM(Object Relational Mapping) of PostreSQL <br>
Travis —A continuous integration service for Testing Applications <br>
Coveralls — A web service to help you track your code coverage over time. <br>
Code Climate — Provides automated code review for maintainability and test coverage. <br>
Babel — To convert ES6 javascript code to ES5 <br>
Winston — A logging library for NodeJS <br>
ES-Doc — Auto generation of indexable documentation <br>

## The database
I only stored the following columns since they were the only ones useful to search against : name, country, admin1, latitude, longitude, population.

Knowing that I needed to make a partial or full search in the future on the name of the city, I realized I could use trigrams for partial matches on the strings, and the search would be optimized since Sequelize creates a mapped index around the city column for every partial word trigram (3 letters) instead of a full word. The type of index used is called a GIN which stands for Generalized Inverted Index. 

Luckily Postgres has an easy trigram plugin that can be installed through a migration file. 

Sequelize can also automatically create my table for 'cities' based on my cities model I created.

## Seeding the database
The database was populated by CSV through a seed function. A simple csv parser is used, taking into account for the tab delimiter.

The admin1 column represented the 2 letter state or province, but in the case of Canadian entries, an index was given instead. So a switch statement was made to make a proper conversion.  

## Query
All query parameters are optional except for the search term 'q'

## Scoring 

I base my scoring on 3 criteria. 

1) How close the lat long coordinate given is to the known coordinates of the potential city match. This is calculated using the Haversine formula. The logic being the closer you are to the search, the more likely it is. I then take the inverse of the distance to get a decimal between 0-1 that is larger when the distance is small.

2) How large is the population of the potential match vs the total population calculated from the sum of all populations in the TSV file. 

3) How similar the string query was to the potential match. This was done using string-similarity npm package. 

Since each criteria on its own could have a value between 0-1, I only want each criteria to carry 1/3 weight on the score so I multiply each by 1/3 . If the coordinates are missing, they each have 1/2 weight. 

# Extra
## Continuous Integration
A continuous integration pipeline was set up using TravisCI for building and running tests on commit. Tests are done using Mocha and Chai. Code coverage is tracked and analyzed using CodeCov, Coveralls, and CodeClimate. 

## Logger and Util
A custom logging formatter was created to standardize the logging, as well as add some color to the output. 
A util class was made for standardizing the request responses as well as status codes, error messages, success case... 

## Frontend
A small frontend was setup for the sake of extensibility if needed using Sass. 
