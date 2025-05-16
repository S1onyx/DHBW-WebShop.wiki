# 📄 Anleitung: Neue HTML-Seite erstellen (für GitHub Pages / Wiki geeignet)
## Diese Seite erklärt, wie du eine neue HTML-Seite erstellst, die sich in das bestehende System mit dynamisch geladenem Header, Footer und optionalen API-Inhalten einfügt.

### 🧱 Grundstruktur einer neuen Seite

```html
<!DOCTYPE html>
<html lang="de">
<head>
  <meta charset="UTF-8" />
  <title>Meine Neue Seite</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <link rel="stylesheet" href="css/styles.css" />
</head>
<body>
  <div id="header"></div>

  <main>
    <section class="content">
      <h1>Willkommen auf meiner Seite</h1>
      <p>Hier steht dein Inhalt.</p>
    </section>
  </main>

  <div id="footer"></div>

  <script src="js/main.js"></script>
  <!-- Optional: eigene Logik -->
  <script src="js/deineSeite.js"></script>
</body>
</html>

```
### 🔁 Wichtig: id="header" und id="footer" müssen exakt so heißen, da sie dynamisch geladen werden.



### 🔁 Dynamisches Laden von Header & Footer

### Die Datei main.js kümmert sich um das Nachladen der header.html und footer.html:
```js
function loadPartial(id, file) {
  fetch(file)
    .then(res => res.text())
    .then(data => {
      document.getElementById(id).innerHTML = data;
    });
}

document.addEventListener("DOMContentLoaded", () => {
  loadPartial("header", "header.html");
  loadPartial("footer", "footer.html");
});
```

## 💡 Best Practices

### Verwende rem, vw, vh im CSS – vermeide px



# 🧪 Beispiel: Produktseite mit Daten aus API

```js
const params = new URLSearchParams(window.location.search);
const id = params.get("id");

fetch(`/api/products/${id}`)
  .then(res => res.json())
  .then(data => {
    document.querySelector(".product-title").textContent = data.name;
    document.querySelector(".product-description").textContent = data.description;
    document.querySelector(".product-price").textContent = `Preis: ${data.price} €`;
    document.querySelector(".product-stock").textContent = `Auf Lager: ${data.stock} Stück`;
  });
```
## ✅ Checkliste für neue Seiten
** Neue HTML-Datei angelegt**

 **div#header und div#footer enthalten**

 **main.js eingebunden**

 **Optional: eigene JavaScript-Datei eingebunden**

 **Inhalte getestet (auch bei leerem Inhalt)**

 **CSS in rem, vw, vh**

### 📁 Optional: Template zum Kopieren
```html
<!DOCTYPE html>
<html lang="de">
<head>
  <meta charset="UTF-8" />
  <title>Seitentitel</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <link rel="stylesheet" href="css/styles.css" />
</head>
<body>
  <div id="header"></div>

  <main>
    <section class="content">
      <h1>Titel</h1>
      <p>Beschreibung ...</p>
    </section>
  </main>

  <div id="footer"></div>

  <script src="js/main.js"></script>
</body>
</html>
```