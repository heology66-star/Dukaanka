<!DOCTYPE html>
<html lang="so">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Dukaan Ganacsi</title>

  <style>
    *{
      margin:0;
      padding:0;
      box-sizing:border-box;
      font-family: Arial, sans-serif;
    }

    body{
      background:#f4f4f4;
      color:#333;
    }

    header{
      background:#0d6efd;
      color:white;
      padding:20px;
      text-align:center;
    }

    nav{
      background:#084298;
      padding:10px;
      text-align:center;
    }

    nav a{
      color:white;
      text-decoration:none;
      margin:0 15px;
      font-weight:bold;
    }

    .hero{
      padding:50px;
      text-align:center;
      background:white;
    }

    .hero h1{
      margin-bottom:15px;
      font-size:40px;
    }

    .container{
      width:90%;
      max-width:1000px;
      margin:30px auto;
    }

    .section{
      background:white;
      padding:25px;
      margin-bottom:20px;
      border-radius:10px;
      box-shadow:0 2px 10px rgba(0,0,0,0.1);
    }

    .section h2{
      margin-bottom:15px;
      color:#0d6efd;
    }

    input, textarea, select{
      width:100%;
      padding:12px;
      margin-top:10px;
      border:1px solid #ccc;
      border-radius:5px;
    }

    button{
      margin-top:15px;
      padding:12px 20px;
      border:none;
      background:#0d6efd;
      color:white;
      border-radius:5px;
      cursor:pointer;
      font-size:16px;
    }

    button:hover{
      background:#084298;
    }

    footer{
      background:#0d6efd;
      color:white;
      text-align:center;
      padding:15px;
      margin-top:30px;
    }
  </style>
</head>

<body>

  <header>
    <h1>Dukaan Ganacsi</h1>
    <p>Kusoo dhawoow adeegga delivery-ga iyo adeegga macaamiisha</p>
  </header>

  <nav>
    <a href="#delivery">Delivery</a>
    <a href="#order">Dalab</a>
    <a href="#complaint">Cabasho</a>
  </nav>

  <section class="hero">
    <h1>Degdeg u Dalbo Alaabtaada</h1>
    <p>Waxaan kuu keeneynaa adeeg delivery oo fudud oo ammaan ah.</p>
  </section>

  <div class="container">

    <!-- Delivery Section -->
    <div class="section" id="delivery">
      <h2>Codso Delivery</h2>

      <form>
        <input type="text" placeholder="Magacaaga" required>

        <input type="tel" placeholder="Lambarkaaga" required>

        <input type="text" placeholder="Goobta aad joogto" required>

        <textarea rows="4" placeholder="Qor waxa aad rabto in laguu keeno"></textarea>

        <button type="submit">Dir Codsiga</button>
      </form>
    </div>

    <!-- Order Section -->
    <div class="section" id="order">
      <h2>Soo Gudbi Baahidaada</h2>

      <form>
        <input type="text" placeholder="Magacaaga">

        <input type="email" placeholder="Email-kaaga">

        <select>
          <option>Dooro Qaybta</option>
          <option>Cunto</option>
          <option>Dharka</option>
          <option>Qalabka</option>
          <option>Kale</option>
        </select>

        <textarea rows="5" placeholder="Qor baahidaada ama dalabkaaga"></textarea>

        <button type="submit">Gudbi Dalabka</button>
      </form>
    </div>

    <!-- Complaint Section -->
    <div class="section" id="complaint">
      <h2>Cabashooyinka Macaamiisha</h2>

      <form>
        <input type="text" placeholder="Magacaaga">

        <textarea rows="5" placeholder="Qor cabashadaada"></textarea>

        <button type="submit">Dir Cabashada</button>
      </form>
    </div>

  </div>

  <footer>
    <p>© 2026 Dukaan Ganacsi - Dhammaan xuquuqdu way xifdisan tahay.</p>
  </footer>

</body>
</html>
