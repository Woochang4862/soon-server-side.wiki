Welcome to the soon-server-side wiki!
This is a list of supported methods by the library:

Base Url : 18.216.191.23:3000/

|API resource|Lib function name|HTTP method|
|---|---|---|
|get all the genres|api/genre/all|GET|
|get movies with company|api/movie/company/:id/:page|GET|
|get movies with genre|api/movie/genre/:id/:page|GET|
|get movies with date|api/movie/date/:date/:page|GET|
|multi search|api/search/multi/:query/:page|GET|
|search movies|api/search/multi/:query/:page|GET|
|search companies|api/search/multi/:query/:page|GET|
|get details|api/movie/detail/:id|GET|
|get This Month Movie|api/movie/TMM/:page|GET|