<!DOCTYPE html>
<html lang="it">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ATR Services</title>
<style>
    body {
        font-family: Arial, sans-serif;
        margin: 0;
        padding: 0;
        background: #f4f4f4;
        color: #333;
    }
    header {
        background: #2c3e50;
        color: white;
        text-align: center;
        padding: 25px 10px;
    }
    header h1 {
        margin: 0;
        font-size: 2.2em;
    }
    header p {
        margin: 5px 0 0;
        font-size: 1.1em;
    }
    nav {
        background: #34495e;
        text-align: center;
        padding: 10px 0;
    }
    nav a {
        color: white;
        text-decoration: none;
        margin: 0 15px;
        font-weight: bold;
    }
    section {
        padding: 20px 15px;
        max-width: 900px;
        margin: 0 auto;
    }
    section h2 {
        color: #2c3e50;
        margin-bottom: 15px;
        text-align: center;
    }
    .service-list ul {
        list-style: none;
        padding: 0;
    }
    .service-list li {
        background: white;
        margin: 10px 0;
        padding: 15px;
        border-radius: 8px;
        box-shadow: 0 0 8px rgba(0,0,0,0.1);
    }
    .booking, .contact {
        background: white;
        padding: 20px;
        border-radius: 8px;
        box-shadow: 0 0 10px rgba(0,0,0,0.1);
        margin-bottom: 25px;
    }
    form input, form textarea, form select, form button {
        width: 100%;
        padding: 10px;
        margin: 10px 0;
        border-radius: 5px;
        border: 1px solid #ccc;
        box-sizing: border-box;
    }
    form button {
        background: #2c3e50;
        color: white;
        border: none;
        cursor: pointer;
        font-weight: bold;
    }
    form button:hover {
        background: #34495e;
    }
    footer {
        background: #2c3e50;
        color: white;
        text-align: center;
        padding: 15px;
    }
</style>
</head>
<body>

<header>
    <h1>ATR Services</h1>
    <p>Servizi professionali di riparazione e manutenzione domestica in Italia</p>
</header>

<nav>
    <a href="#about">About</a>
    <a href="#services">Services</a>
    <a href="#booking">Book Service</a>
    <a href="#contact">Contact</a>
</nav>

<section id="about">
    <h2>About ATR Services</h2>
    <p>
    ATR Services offre servizi professionali di riparazione e manutenzione domestica in Italia con l’obiettivo di aiutare le persone a risolvere rapidamente i problemi della casa con un servizio affidabile, veloce ed economico. Sappiamo che quando una lavatrice, un condizionatore o un impianto domestico smette di funzionare può creare molti problemi e disagi; per questo ATR Services è sempre pronto a offrire assistenza nel minor tempo possibile.

    Offriamo diversi tipi di servizi per la casa, tra cui la riparazione di lavatrici, la manutenzione di condizionatori e climatizzatori, lavori di idraulica come tubi, acqua e perdite, installazioni e riparazioni elettriche, e manutenzione di porte e finestre. Offriamo anche piccoli lavori di manutenzione domestica per aiutare i clienti a mantenere la casa sicura, pulita e funzionante.

    Il nostro processo di lavoro è semplice: il cliente ci contatta, descrive il problema e noi organizziamo l’intervento il prima possibile. Lavoriamo con professionalità, attenzione e rispetto per garantire sempre un servizio di qualità. Uno dei punti più importanti di ATR Services è il prezzo: cerchiamo sempre di offrire tariffe tra le più basse della zona, mantenendo allo stesso tempo un buon livello di qualità nel lavoro. La soddisfazione del cliente è la nostra priorità.
    </p>
</section>

<section id="services" class="service-list">
    <h2>Our Services</h2>
    <ul>
        <li>Riparazione di lavatrici</li>
        <li>Riparazione di condizionatori e climatizzatori</li>
        <li>Lavori di idraulica</li>
        <li>Installazioni e riparazioni elettriche</li>
        <li>Manutenzione di porte e finestre</li>
    </ul>
</section>

<section id="booking" class="booking">
    <h2>Book a Service</h2>
    <form>
        <input type="text" placeholder="Name" required>
        <input type="email" placeholder="Email" required>
        <select required>
            <option value="">Select Service</option>
            <option value="AC Repair">AC Repair</option>
            <option value="Washing Machine">Washing Machine Repair</option>
            <option value="Plumbing">Plumbing</option>
            <option value="Electric">Electric Work</option>
            <option value="Other">Other</option>
        </select>
        <textarea placeholder="Additional Details" rows="4"></textarea>
        <button type="submit">Book Now</button>
    </form>
</section>

<section id="contact" class="contact">
    <h2>Contact Us</h2>
    <p>Email: atrservices@example.com</p>
    <p>Phone: +39 123 456 789</p>
    <p>Location: Italy</p>
</section>

<footer>
    <p>© 2026 ATR Services. All Rights Reserved.</p>
</footer>

</body>
</html>
