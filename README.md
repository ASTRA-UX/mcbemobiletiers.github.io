# mcbemobiletiers.github.io
TOP MOBILE PLAYERS FROM AS, NA, EU!
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Tier Hub</title>

<style>
    * {
        margin: 0;
        padding: 0;
        box-sizing: border-box;
        font-family: Arial, sans-serif;
    }

    body {
        background: #0f172a;
        color: white;
    }

    header {
        display: flex;
        justify-content: space-between;
        padding: 20px 40px;
        background: #020617;
        align-items: center;
    }

    header h1 {
        color: #38bdf8;
    }

    nav a {
        margin-left: 20px;
        text-decoration: none;
        color: white;
        transition: 0.3s;
    }

    nav a:hover {
        color: #38bdf8;
    }

    .hero {
        text-align: center;
        padding: 80px 20px;
    }

    .hero h2 {
        font-size: 40px;
        margin-bottom: 10px;
    }

    .hero p {
        color: #94a3b8;
    }

    .search-box {
        margin-top: 20px;
    }

    .search-box input {
        padding: 10px;
        width: 250px;
        border-radius: 10px;
        border: none;
        outline: none;
    }

    .container {
        padding: 40px;
    }

    .grid {
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
        gap: 20px;
    }

    .card {
        background: #020617;
        padding: 20px;
        border-radius: 15px;
        transition: 0.3s;
        cursor: pointer;
        border: 1px solid transparent;
    }

    .card:hover {
        transform: translateY(-5px);
        border: 1px solid #38bdf8;
    }

    .card h3 {
        margin-bottom: 10px;
    }

    .card p {
        color: #94a3b8;
        font-size: 14px;
    }

    footer {
        text-align: center;
        padding: 20px;
        background: #020617;
        margin-top: 40px;
        color: #64748b;
    }
</style>
</head>

<body>

<header>
    <h1>TierHub</h1>
    <nav>
        <a href="#">Home</a>
        <a href="#">Tiers</a>
        <a href="#">Games</a>
        <a href="#">About</a>
    </nav>
</header>

<section class="hero">
    <h2>Find the Best Game Tiers</h2>
    <p>Explore rankings, builds, and guides</p>

    <div class="search-box">
        <input type="text" id="search" placeholder="Search tiers...">
    </div>
</section>

<section class="container">
    <div class="grid" id="cardContainer">
        
        <div class="card">
            <h3>Minecraft PvP</h3>
            <p>Top weapons and strategies</p>
        </div>

        <div class="card">
            <h3>Valorant Agents</h3>
            <p>Best agents ranked</p>
        </div>

        <div class="card">
            <h3>Fortnite Weapons</h3>
            <p>Weapon tier list</p>
        </div>

        <div class="card">
            <h3>League of Legends</h3>
            <p>Champion rankings</p>
        </div>

    </div>
</section>

<footer>
    <p>© 2026 TierHub. All rights reserved.</p>
</footer>

<script>
    const searchInput = document.getElementById("search");
    const cards = document.querySelectorAll(".card");

    searchInput.addEventListener("keyup", function() {
        const value = this.value.toLowerCase();

        cards.forEach(card => {
            const text = card.textContent.toLowerCase();
            card.style.display = text.includes(value) ? "block" : "none";
        });
    });
</script>

</body>
</html>
