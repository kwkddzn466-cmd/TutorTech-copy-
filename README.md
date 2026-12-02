<!DOCTYPE html>

<html lang="en">

<head>

  <meta charset="UTF-8">

  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <title>TutorTech</title>

  <style>

    body {

      margin: 0;

      font-family: Arial, sans-serif;

      background: #f4f7fc;

      color: #172b4d;

    }

    header {

      background: #123b70;

      color: white;

      padding: 22px;

      text-align: center;

    }

    .hero {

      text-align: center;

      padding: 65px 20px;

    }

    .hero h1 {

      font-size: 38px;

    }

    .hero p {

      font-size: 18px;

      color: #52647c;

    }

    button {

      background: #1769aa;

      color: white;

      border: none;

      padding: 14px 25px;

      border-radius: 8px;

      font-size: 16px;

    }

    .subjects {

      padding: 25px;

      text-align: center;

    }

    .cards {

      display: grid;

      grid-template-columns: repeat(2, 1fr);

      gap: 15px;

      max-width: 600px;

      margin: auto;

    }

    .card {

      background: white;

      padding: 25px 10px;

      border-radius: 12px;

      box-shadow: 0 2px 8px #dce3ed;

    }

  </style>

</head>

<body>

  <header>

    <h2>TutorTech 🎓</h2>

    <p>Learn Better. Achieve More.</p>

  </header>

  <section class="hero">

    <h1>Find the Right Teacher!</h1>

    <p>Connecting students with teachers

    to make learning easier and more accessible.</p>

    <button onclick="document.getElementById('subjects').scrollIntoView()">

      Find a Teacher

    </button>

  </section>

  <section class="subjects" id="subjects">

    <h2>Choose Your Subject</h2>

    <div class="cards">

      <div class="card">📐 Mathematics</div>

      <div class="card">🔬 Science</div>

      <div class="card">⚛️ Physics</div>

      <div class="card">🧬 Biology</div>

      <div class="card">🧪 Chemistry</div>

      <div class="card">📚 Business</div>

    </div>

  </section>

</body>

</html>