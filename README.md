# Haus-Ordnung-Stefan.de
<!DOCTYPE html>
<html lang="de">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Haus & Ordnung – Stefan | Gera</title>
  <style>
    /* Allgemeine Styles */
    body {
      font-family: Arial, sans-serif;
      margin: 0;
      padding: 0;
      line-height: 1.6;
      color: #333;
      background-color: #f7f7f7;
    }
    a { text-decoration: none; color: #007BFF; }
    a:hover { text-decoration: underline; }

    header {
      background-color: #007BFF;
      color: white;
      padding: 20px 0;
      text-align: center;
    }
    header h1 { margin: 0; }
    nav {
      margin-top: 10px;
    }
    nav a {
      margin: 0 15px;
      color: white;
      font-weight: bold;
    }

    section {
      padding: 40px 20px;
      max-width: 1000px;
      margin: 0 auto;
      background-color: white;
      margin-bottom: 20px;
      border-radius: 8px;
      box-shadow: 0 2px 8px rgba(0,0,0,0.1);
    }

    h2 {
      color: #007BFF;
      margin-top: 0;
    }

    ul {
      list-style-type: square;
      padding-left: 20px;
    }

    footer {
      text-align: center;
      padding: 20px;
      background-color: #333;
      color: white;
    }

    /* Kontaktformular Styles */
    form {
      display: flex;
      flex-direction: column;
    }
    form input, form textarea {
      padding: 10px;
      margin-bottom: 15px;
      border: 1px solid #ccc;
      border-radius: 5px;
      font-size: 16px;
      width: 100%;
      box-sizing: border-box;
    }
    form button {
      padding: 10px;
      background-color: #007BFF;
      color: white;
      border: none;
      border-radius: 5px;
      font-size: 16px;
      cursor: pointer;
    }
    form button:hover {
      background-color: #0056b3;
    }

    @media (max-width: 600px) {
      nav a { display: block; margin: 10px 0; }
    }
  </style>
</head>
<body>

  <header>
    <h1>Haus & Ordnung – Stefan</h1>
    <nav>
      <a href="#leistungen">Leistungen</a>
      <a href="#ueberuns">Über uns</a>
      <a href="#kontakt">Kontakt</a>
    </nav>
  </header>

  <section id="startseite">
    <h2>Willkommen bei Haus & Ordnung – Stefan</h2>
    <p>Wir bieten Ihnen professionelle Unterstützung rund ums Haus – von kleinen Reparaturen über Entrümpelungen bis hin zum Winterdienst. Zuverlässigkeit, Sauberkeit und Ihre Zufriedenheit stehen bei uns an erster Stelle.</p>
    <ul>
      <li>Hausmeisterdienst</li>
      <li>Entrümpelung & Haushaltsauflösungen</li>
      <li>Kleinreparaturen & Wartungen</li>
      <li>Winterdienst & Schneeräumung</li>
    </ul>
  </section>

  <section id="ueberuns">
    <h2>Über uns</h2>
    <p>Wir sind ein lokales Dienstleistungsunternehmen mit Sitz in Gera. Unser Ziel ist es, Ihnen den Alltag zu erleichtern, indem wir professionelle Haus- und Gebäudeservices bieten. Mit Erfahrung, Engagement und einem Auge fürs Detail kümmern wir uns um alles, was rund ums Haus anfällt.</p>
  </section>

  <section id="leistungen">
    <h2>Unsere Leistungen</h2>
    <h3>Hausmeisterdienst</h3>
    <ul>
      <li>Regelmäßige Kontrolle und Pflege Ihrer Immobilie</li>
      <li>Kleinreparaturen und Wartungsarbeiten</li>
      <li>Pflege von Außenanlagen</li>
    </ul>

    <h3>Entrümpelung & Haushaltsauflösungen</h3>
    <ul>
      <li>Fachgerechte Entsorgung von Sperrmüll und Abfällen</li>
      <li>Organisation kompletter Haushaltsauflösungen</li>
      <li>Schnelle und saubere Abwicklung</li>
    </ul>

    <h3>Kleinreparaturen</h3>
    <ul>
      <li>Reparaturen rund ums Haus</li>
      <li>Austausch defekter Elemente</li>
      <li>Elektro-, Sanitär- und kleinere handwerkliche Arbeiten</li>
    </ul>

    <h3>Winterdienst</h3>
    <ul>
      <li>Schneeräumung & Streuen auf Gehwegen und Einfahrten</li>
      <li>Sicherstellung der Verkehrssicherheit im Winter</li>
      <li>Flexible, zuverlässige Einsätze</li>
    </ul>
  </section>

  <section id="kontakt">
    <h2>Kontakt</h2>
    <p>Adresse: Aga-Schul-Str. 4, 07554 Gera</p>
    <p>Telefon: +49 1578 2124298</p>
    <p>E-Mail: <a href="mailto:stefan.blanaru.54@gmail.com">stefan.blanaru.54@gmail.com</a></p>

    <form action="mailto:stefan.blanaru.54@gmail.com" method="post" enctype="text/plain">
      <input type="text" name="name" placeholder="Ihr Name" required>
      <input type="email" name="email" placeholder="Ihre E-Mail" required>
      <textarea name="nachricht" rows="5" placeholder="Ihre Nachricht" required></textarea>
      <button type="submit">Nachricht senden</button>
    </form>
  </section>

  <footer>
    &copy; 2026 Haus & Ordnung – Stefan | Gera | Telefon: +49 1578 2124298
  </footer>

</body>
</html>

