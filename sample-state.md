```js
{
	entities: {
		users: {},
		movies: { movieID: {movie},
                genres: { genreId: genreName},
                actors: {},
                castings: {},
                moviesByGenres: {genreId: {movieID: {movie}},
                userMoviesWatchlist: {},
                comments: {},         
	},
	session: {
		currentUser: 1
	},
	errors: {
		userErrors: [],
		sessionErrors: [],
		postErrors: []
	}
}
```