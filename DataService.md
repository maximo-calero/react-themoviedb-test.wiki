Taking the advantages of Typescript I created a DataService that implements IDataService interface located in the DataServiceInterfaces.ts file to have all methods related with the API. 

The idea is have the option to work with a mock service to avoid interact always with the final API. In my case I use for mock API json-server. In this case this option is pending to implement.

To implement the functionality of this application I implemented these methods:
* **getConfiguration**: To have a basic configuration of API like the image sizes.
* **searchMovies**: To search movies based in a text query.
* **searchTvShows**: To search TV shows based in a text query.
* **getGenres**: To get all genres related with movies or tv shows.
* **getKeywords**: To get the Keywords asoociated to a movie or tv show.
* **getRatedMovie**: To get the rate applied to a movie. 
* **getAccountRatedMovies**: To get all rated movies of the account.
* **rateMovie**: To rate a movie.

The last three methods require a session_id, and to get it we need to follow the instructions detailed in the following article:

[How to get a session_id](https://developers.themoviedb.org/3/authentication/how-do-i-generate-a-session-id)

The DataService class use a model defined in the model folder. 

![Model and Service folder](https://user-images.githubusercontent.com/35887433/74609317-557bcc00-50e9-11ea-982b-3800cdca720d.PNG)