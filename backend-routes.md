# Backend Routes

## HTML

* GET / StaticPagesController#root

## API Endpoints

### users

* POST /api/users - sign up

### session

* POST /api/session - log in
* DELETE /api/session - log out

### movies

* GET /api/movies - returns relevant movies (filtered by data/params)
* GET /api/movies/:id - returns movie

### genres

* GET /api/genres - returns lists of movies wrapped by relevant genres (filtered by data/params)
* GET /api/genres/:id - returns list of movies of selected genre

### watch-list

* GET /api/watchlist/ - returns lists of movies that belong to the current user watch-list
* POST /api/watchlist/:movieId - adds the selected movie to the current user's watch-list
* DELETE /api/watchlist/:movieId - removes the selected movie from the current user's watch-list