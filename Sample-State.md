<pre>
{
    entities: {
        users: {
            1: {
                id: 1,
                email: henrytan@gmail.com,
            }
        },

        videos: {
            1: {
                title: "Avengers Infinity War",
                director: "Anthony Russo, Joe Russo",
                description: "Superheros amass to stop intergalactic sociopath Thanos from acquiring a full set of infinity Stones and wiping out half of all life in the universe",
                cast: "Robert Downey Jr., Josn Brolin, Mark Ruffalo, Tom Hiddleston, Chris Evans, Chris Hemsworth, Jeremy Renner, Chris Pratt, Elizabeth Olsen, Sebastian Stan, Benedict Cumberbatch",
                year: "2018",
                match_percentage: "96% Match",
                maturity_rating: "PG-13",
                genres: "Action & Adventure, Adventures, Comic Book, Superhero Movie",
                duration: "2h 29m",
                on_user_list: true,
                show_type: "movie",
                genre_id: [1, 4, 7, 8]


            },
            2: {
                title: "Breaking Bad",
                director: "Vince Gilligan",
                description: ,
                cast: "Bryan Cranston, Aaron Paul, Anna Gunn, Dean Norris, Betsy Brandt, R.J. Mitte, Bob Odenkirk, Steve Michael Quezada, Jonathan Banks, Giancarlo Esposito",
                year: "2013",
                match_percentage: "96% Match",
                maturity_rating: "TV-MA",
                genres: "TV Thrillers, TV Dramas, Crime TV Shows",
                duration: ,
                on_user_list: true,
                show_type: "episodic",
                genre_id: [2, 3, 9]


            },
            3: {
                title: ,
                director: ,
                description: ,
                cast: ,
                year: ,
                match_percentage: ,
                maturity_rating: ,
                genres: ,
                duration: ,
                on_user_list: ,
                show_type: ,
                genre_id: []
            }
        },

        genres: {
            1: {
                id: 1,
                genre: "Action & Adventure"
            },
            2: {
                id: 2,
                genre: "TV Thrillers"
            },
            3: {
                id: 3,
                genre: "TV Dramas"
            },
            4: {
                id: 4,
                genre: "Adventures"
            },
            7: {
                id: 7,
                genre: "Comic Book"
            },
            8: {
                id: 8,
                genre: "Superhero Movie"
            },
            9: {
                id: 9,
                genre: "Crime TV Shows"
            }
        },

        my_lists: {
            1: {
                id: ,
                video_id: []
            },
            2: {
                id: ,
                video_id: []
            }
        },

        ui: {
            loading: true/false
        },

        errors: {
            login: ["Incorrect username/password combination"],
            signUpForm; ["Password must be at least 7 characters long"]
        },

        session: { currentUserId: 5 }
    }
}

</pre>