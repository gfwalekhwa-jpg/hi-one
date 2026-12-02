
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Top 20 Stop-Motion Animated Movies</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background: #101018;
    color: #fff;
    line-height: 1.6;
}

header {
    text-align: center;
    padding: 65px 20px;
    background: linear-gradient(135deg, #21172d, #111827, #35202a);
}

header h1 {
    font-size: clamp(30px, 5vw, 48px);
    margin-bottom: 12px;
    color: #f5c76b;
}

header p {
    color: #ddd;
    font-size: 17px;
}

.container {
    max-width: 1250px;
    margin: auto;
    padding: 30px 20px;
}

.intro {
    text-align: center;
    margin-bottom: 30px;
    color: #ccc;
}

.search-box {
    display: block;
    width: 100%;
    max-width: 500px;
    padding: 14px 18px;
    margin: 0 auto 35px;
    border: 1px solid #444;
    border-radius: 25px;
    background: #20202c;
    color: white;
    font-size: 16px;
    outline: none;
}

.search-box:focus {
    border-color: #f5c76b;
}

.movie-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 25px;
}

.movie-card {
    background: #1c1c29;
    border-radius: 13px;
    overflow: hidden;
    border: 1px solid #333;
    transition: transform .3s, box-shadow .3s;
}

.movie-card:hover {
    transform: translateY(-7px);
    box-shadow: 0 10px 30px #0008;
}

.poster {
    width: 100%;
    height: 350px;
    object-fit: cover;
    background: #30303d;
    display: block;
}

.movie-info {
    padding: 19px;
}

.rank {
    color: #f5c76b;
    font-weight: bold;
    font-size: 14px;
}

.movie-info h2 {
    font-size: 19px;
    margin: 7px 0;
}

.year {
    color: #aaa;
    font-size: 14px;
    margin-bottom: 10px;
}

.description {
    color: #ccc;
    font-size: 14px;
    margin-bottom: 15px;
}

.movie-links {
    display: flex;
    gap: 12px;
    flex-wrap: wrap;
}

.movie-links a {
    color: #f5c76b;
    text-decoration: none;
    font-size: 13px;
}

.movie-links a:hover {
    text-decoration: underline;
}

.loading {
    text-align: center;
    padding: 30px;
    color: #f5c76b;
}

footer {
    text-align: center;
    padding: 35px 15px;
    background: #171722;
    color: #aaa;
    margin-top: 50px;
}

@media(max-width: 600px) {
    header {
        padding: 40px 15px;
    }

    .movie-grid {
        grid-template-columns: repeat(2, minmax(0, 1fr));
        gap: 12px;
    }

    .poster {
        height: 230px;
    }

    .movie-info {
        padding: 12px;
    }

    .movie-info h2 {
        font-size: 16px;
    }
}
</style>
</head>

<body>

<header>
    <h1>🎬 Top 20 Stop-Motion Animated Movies</h1>
    <p>WatchMojo's countdown of the greatest stop-motion films ever made.</p>
</header>

<main class="container">

    <div class="intro">
        <h2>Discover the Magic of Stop-Motion</h2>
        <p>
        From dark fantasy and gothic adventures to hilarious
        comedies and emotional masterpieces, explore 20
        unforgettable animated films.
        </p>
    </div>

    <input
        type="text"
        id="search"
        class="search-box"
        placeholder="🔍 Search movies..."
        aria-label="Search movies"
    >

    <div id="loading" class="loading">
        Loading movie information and posters...
    </div>

    <div class="movie-grid" id="movieGrid"></div>

</main>

<footer>
    <p>🎥 Top 20 Stop-Motion Animated Movies</p>
    <p>Movie descriptions and images are sourced from Wikipedia.</p>
    <p>Fan-made movie collection • 2026</p>
</footer>

<script>

const movies = [
    {
        title: "The Nightmare Before Christmas",
        year: 1993,
        director: "Henry Selick",
        genre: "Fantasy / Musical",
        imdb: "tt0107688",
        description: "Jack Skellington, the Pumpkin King of Halloween Town, discovers Christmas Town and decides to bring the magic of Christmas to his spooky world."
    },
    {
        title: "Fantastic Mr. Fox",
        year: 2009,
        director: "Wes Anderson",
        genre: "Adventure / Comedy",
        imdb: "tt0432283",
        description: "An adventurous fox secretly returns to stealing from three wealthy farmers, putting his family and animal community in danger."
    },
    {
        title: "Coraline",
        year: 2009,
        director: "Henry Selick",
        genre: "Dark Fantasy / Horror",
        imdb: "tt0327597",
        description: "A young girl discovers a mysterious hidden door leading to an alternate world that seems perfect until its terrifying secrets are revealed."
    },
    {
        title: "Guillermo del Toro's Pinocchio",
        year: 2022,
        director: "Guillermo del Toro and Mark Gustafson",
        genre: "Fantasy / Drama",
        imdb: "tt1488589",
        description: "A wooden puppet magically comes to life and embarks on an emotional journey about love, courage, sacrifice and what it means to be human."
    },
    {
        title: "Wallace & Gromit: The Curse of the Were-Rabbit",
        year: 2005,
        director: "Nick Park and Steve Box",
        genre: "Comedy / Adventure",
        imdb: "tt0312004",
        description: "Wallace and his loyal dog Gromit investigate a giant vegetable-eating creature threatening the village's annual gardening competition."
    },
    {
        title: "Chicken Run",
        year: 2000,
        director: "Peter Lord and Nick Park",
        genre: "Adventure / Comedy",
        imdb: "tt0120630",
        description: "A group of chickens attempts a daring escape from a farm before the owners turn them into chicken pies."
    },
    {
        title: "Marcel the Shell with Shoes On",
        year: 2021,
        director: "Dean Fleischer Camp",
        genre: "Comedy / Drama",
        imdb: "tt15339456",
        description: "A tiny shell with shoes becomes the subject of a documentary as he searches for his missing family and finds unexpected friendship."
    },
    {
        title: "James and the Giant Peach",
        year: 1996,
        director: "Henry Selick",
        genre: "Fantasy / Adventure",
        imdb: "tt0116683",
        description: "A lonely boy travels inside a gigantic magical peach alongside a group of extraordinary insect companions."
    },
    {
        title: "Corpse Bride",
        year: 2005,
        director: "Tim Burton and Mike Johnson",
        genre: "Fantasy / Romance",
        imdb: "tt0121164",
        description: "A shy young groom accidentally marries a mysterious deceased bride and finds himself caught between the worlds of the living and the dead."
    },
    {
        title: "Kubo and the Two Strings",
        year: 2016,
        director: "Travis Knight",
        genre: "Fantasy / Adventure",
        imdb: "tt4302938",
        description: "A young boy with magical musical abilities embarks on an epic quest to discover his family's history and defeat a powerful evil."
    },
    {
        title: "Frankenweenie",
        year: 2012,
        director: "Tim Burton",
        genre: "Horror / Comedy",
        imdb: "tt1142977",
        description: "A young science enthusiast uses electricity to bring his beloved dog Sparky back to life, with unexpected consequences."
    },
    {
        title: "Anomalisa",
        year: 2015,
        director: "Charlie Kaufman and Duke Johnson",
        genre: "Drama / Romance",
        imdb: "tt2401878",
        description: "A lonely motivational speaker experiences an unexpected emotional connection during a business trip, questioning his perception of the world."
    },
    {
        title: "Mary and Max",
        year: 2009,
        director: "Adam Elliot",
        genre: "Drama / Comedy",
        imdb: "tt0978762",
        description: "An unusual friendship develops through letters between a lonely Australian girl and a middle-aged man living in New York."
    },
    {
        title: "ParaNorman",
        year: 2012,
        director: "Chris Butler and Sam Fell",
        genre: "Fantasy / Comedy",
        imdb: "tt1623288",
        description: "A misunderstood boy who can communicate with ghosts must save his town from an ancient curse and a zombie uprising."
    },
    {
        title: "The Pirates! Band of Misfits",
        year: 2012,
        director: "Peter Lord",
        genre: "Adventure / Comedy",
        imdb: "tt1430626",
        description: "An enthusiastic but unsuccessful pirate captain dreams of winning Pirate of the Year while facing unexpected adventures."
    },
    {
        title: "Isle of Dogs",
        year: 2018,
        director: "Wes Anderson",
        genre: "Adventure / Sci-Fi",
        imdb: "tt5104604",
        description: "In a futuristic Japan, a young boy travels to a remote island to find his missing dog after all dogs are banished from the city."
    },
    {
        title: "My Life as a Zucchini",
        year: 2016,
        director: "Claude Barras",
        genre: "Drama / Family",
        imdb: "tt2321405",
        description: "A young boy enters a foster home after a family tragedy and discovers friendship, love and a new sense of belonging."
    },
    {
        title: "Shaun the Sheep Movie",
        year: 2015,
        director: "Mark Burton and Richard Starzak",
        genre: "Comedy / Adventure",
        imdb: "tt2872750",
        description: "Shaun and his sheep friends travel to the big city to rescue their farmer in a hilarious adventure told almost entirely without dialogue."
    },
    {
        title: "The Little Prince",
        year: 2015,
        director: "Mark Osborne",
        genre: "Fantasy / Adventure",
        imdb: "tt1754656",
        description: "A young girl discovers the story of the Little Prince through an eccentric elderly aviator, combining computer animation with beautiful stop-motion sequences."
    },
    {
        title: "Missing Link",
        year: 2019,
        director: "Chris Butler",
        genre: "Adventure / Comedy",
        imdb: "tt6348138",
        description: "A charming explorer joins forces with a mysterious creature to travel across the world in search of the creature's relatives."
    }
];

const grid = document.getElementById("movieGrid");
const loading = document.getElementById("loading");

async function getMovieImage(title) {
    try {
        const url =
            "https://en.wikipedia.org/api/rest_v1/page/summary/" +
            encodeURIComponent(title);

        const response = await fetch(url);

        if (!response.ok) throw new Error("Image unavailable");

        const data = await response.json();

        return data.thumbnail?.source || "";
    } catch (error) {
        return "";
    }
}

function createMovieCard(movie, image) {

    const card = document.createElement("article");
    card.className = "movie-card";

    const poster = document.createElement("img");
    poster.className = "poster";
    poster.alt = movie.title + " movie poster";
    poster.loading = "lazy";

    poster.src = image ||
        "https://placehold.co/400x600/252535/f5c76b?text=" +
        encodeURIComponent(movie.title);

    poster.onerror = () => {
        poster.src =
        "https://placehold.co/400x600/252535/f5c76b?text=Image+Unavailable";
    };

    const info = document.createElement("div");
    info.className = "movie-info";

    const rank = document.createElement("div");
    rank.className = "rank";
    rank.textContent = "#" + movie.rank;

    const title = document.createElement("h2");
    title.textContent = movie.title;

    const year = document.createElement("div");
    year.className = "year";
    year.textContent = movie.year + " • " + movie.genre;

    const director = document.createElement("p");
    director.className = "description";
    director.textContent = "Director: " + movie.director;

    const description = document.createElement("p");
    description.className = "description";
    description.textContent = movie.description;

    const links = document.createElement("div");
    links.className = "movie-links";

    const imdb = document.createElement("a");
    imdb.href = "https://www.imdb.com/title/" + movie.imdb + "/";
    imdb.target = "_blank";
    imdb.rel = "noopener noreferrer";
    imdb.textContent = "IMDb ↗";

    const wiki = document.createElement("a");
    wiki.href = "https://en.wikipedia.org/wiki/" +
        encodeURIComponent(movie.title.replaceAll(" ", "_"));
    wiki.target = "_blank";
    wiki.rel = "noopener noreferrer";
    wiki.textContent = "More Info ↗";

    links.append(imdb, wiki);

    info.append(rank, title, year, director, description, links);
    card.append(poster, info);

    return card;
}

async function displayMovies() {

    const results = await Promise.all(
        movies.map(async (movie, index) => {
            movie.rank = index + 1;
            const image = await getMovieImage(movie.title);
            return createMovieCard(movie, image);
        })
    );

    results.forEach(card => grid.appendChild(card));

    loading.style.display = "none";
}

document.getElementById("search").addEventListener("input", function() {

    const query = this.value.toLowerCase();

    document.querySelectorAll(".movie-card").forEach(card => {
        const title = card.querySelector("h2").textContent.toLowerCase();

        card.style.display = title.includes(query) ? "" : "none";
    });

});

displayMovies();

</script>

<p>
    What Is Stop-Motion Animation?
Stop-motion is a filmmaking technique where physical objects, puppets or models are moved slightly between individual photographs. When the images are played rapidly, the objects appear to move.

Unlike traditional computer animation, stop-motion often involves real handcrafted characters, miniature sets, detailed costumes and practical visual effects. Every movement requires patience and artistic precision.

Studios such as LAIKA, Aardman Animations and independent filmmakers have helped transform this technique into an extraordinary art form.
</p>

</body>
</html>
