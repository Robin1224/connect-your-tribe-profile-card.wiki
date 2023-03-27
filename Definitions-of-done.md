# 📝 Definitions of done:

### ✅ - _Je hebt je visitekaartje gemaakt met Node_

Het visitekaartje is geschreven in Node, te zien in bijvoorbeeld het index.js bestand:

```node
// Importeer express uit de node_modules map
import express, { application } from 'express'

// Maak een nieuwe express app aan
const app = express()
const data = await fetch('https://whois.fdnd.nl/api/v1/member/robin-heijden').then(res => res.json());

// Stel ejs in als template engine en geef de 'views' map door
app.set('view engine', 'ejs')
app.set('views', './views')

// Gebruik de map 'public' voor statische resources
app.use(express.static('public'))

// Maak een route voor de index
app.get('/', function (req, res) {
  res.render('index', data)
})

// Stel het poortnummer in waar express op gaat luisteren
app.set('port', process.env.PORT || 8000)

// Start express op, haal het ingestelde poortnummer op
app.listen(app.get('port'), function () {
  // Toon een bericht in de console en geef het poortnummer door
  console.log(`Application started on http://localhost:${app.get('port')}`)
})
```


### ✅ - _Je kaartje gebruikt gegevens uit de REST API op whois.fdnd.nl_

1. In index.js wordt een get request gedaan naar de whois API:

`const data = await fetch('https://whois.fdnd.nl/api/v1/member/robin-heijden').then(res => res.json());`

2. Vervolgens wordt deze data doorgegeven aan de pagina in de route functie voor de root URL:
```node
app.get('/', function (req, res) {
  res.render('index', data)
})
```

3. Uiteindelijk wordt deze data op de pagina via ejs getoond:
```ejs
<div class="window-content">
  <img src="<%= member.avatar %>" alt="Selfie" />
  <p class="window-content-text">
    <%= member.bio.html %>
  </p>
</div>
```

### ✅ - _Je kaartje is gepubliceerd via cyclic.sh_

Het kaartje is gepubliceerd op cyclic, en is te vinden op: 
[https://odd-jade-walrus-tie.cyclic.app/](https://odd-jade-walrus-tie.cyclic.app/)

### ❎ - _Het eindresultaat gedocumenteerd in de Readme aan de hand van de DLC_

Het proces heb ik helaas niet gedocumenteerd tijdens deze sprint.