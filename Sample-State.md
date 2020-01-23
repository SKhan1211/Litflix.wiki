```javascript
{ 
  entities: { 
    movies: {
      1: {
        id: 1,
        title: "The Irishman",
        description: "Hit man Frank Sheeran looks back at the secrets he kept as a loyal member of the Bufalino crime family in this acclaimed film from Martin Scorsese.",
        rating: "R",
        year: 2019,
        imageUrl: "url.png",
        videoUrl: "video.mp4",
        length: "3h 29m",
        starring_actors: Robert De Niro, Al Pacino,
        genres: Dramas, Crime Dramas
      },
      2: {
        id: 2
        title: "6 Underground",
        description: "After faking his death, a tech billionaire recruits a team of international operatives for a bold and bloody mission to take down a brutal dictator.",
        rating: "R",
        year: 2019,
        imageUrl: "url.png",
        videoUrl: "video.mp4",
        length: "2h 8m",
        starring_actors: Ryan Reynolds, Mélanie Laurent
        genres: Action & Adventure
      },
      3: {
        id: 3
        title: "Spiderman: Into the Spider-verse",
        description: "After being bitten by a radioactive spider, Brooklyn teen Miles Morales gets a crash course in web-slinging from his alternate-dimension counterparts.",
        rating: "PG",
        year: 2018,
        imageUrl: "url.png",
        videoUrl: "video.mp4",
        length: "1h 56m",
        starring_actors: Shameik Moore, Jake Johnson
        genres: Action & Adventure
      }
    },
    genres: {
      1: {
        id: 1,
        name: "romance"
      },
      2: {
        id: 2,
        name: "thriller"
      },
      3: {
        id: 3,
        name: "comedy"
      }
    },
    movieGenres: {
      1: {
        id: 1,
        movieId: 3,
        genreId: 1
      },
      2: {
        id: 2,
        movieId: 3,
        genreId: 2
      },
      3: {
        id: 3,
        movieId: 1,
        genreId: 3
      }
    }
  },
  lists: {
    1: {
      id: 1,
      title: "Rainy Days In",
      userId: 1
    }
    2: {
      id: 2,
      title: "For Kelly's Holiday Party",
      userId: 1
    }
    3: {
      id: 3,
      title: "To show the BF",
      userId: 2
    }
  },
  listItems: {
    1: {
      id: 1,
      listId: 1,
      movieId: 3
    },
    2: {
      id: 2,
      listId: 1,
      movieId: 16
    },
    3: {
      id: 2,
      listId: 1,
      movieId: 54
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    session: ["Invalid username or password"]
  },
  session: {
    currentUser: {
      id: 1,
      username: "skittlydoo",
      email: "iloveskittles@email.com"
    }
  }
}