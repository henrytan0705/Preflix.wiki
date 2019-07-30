<pre>

{
    entities: {
        users: {
            1: {
                id: 1,
                email: henrytan@gmail.com,
                users_list:[1,2]
            },
        },

        videos: {
            1: {
                title: "Avengers Infinity War",
                description: "Superheros amass to stop intergalactic sociopath Thanos from acquiring a full set of infinity Stones and wiping out half of all life in the universe.",
                year: "2018",
            },
            2: {
                title: "Ralph Breaks The Internet",
                description: "When video-game bad guy Ralph and best friend Vanellope discover a way onto the internet, they set off on a mission to save her broken game.",
                year: "2018",
            },
            3: {
                title: "The Incredibles 2",
                description: "When Elastigirl gets recruited for a high-profile crime-fighting mission, Mr. Incredible takes on his toughest assignement ever: full-time parenting.",
                year: "2018",
            }
        },

        ui: {
            loading: true/false
        },

        errors: {
            login: ["Incorrect username/password combination"],
            signUpForm: ["Password must be at least 7 characters long"]
        },

        session: { currentUserId: 1 }
    }
}

</pre>