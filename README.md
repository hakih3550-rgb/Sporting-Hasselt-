<!DOCTYPE html>
<html lang="nl">
<head>
  <meta charset="UTF-8">
  <title>Stem op Sporting Hasselt</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      text-align: center;
      margin-top: 50px;
      background-color: #f0f0f0;
    }
    h1 {
      color: #333;
    }
    button {
      padding: 10px 20px;
      margin: 10px;
      font-size: 18px;
      cursor: pointer;
      border: none;
      border-radius: 5px;
    }
    .ja {
      background-color: #4CAF50;
      color: white;
    }
    .nee {
      background-color: #f44336;
      color: white;
    }
    .resultaat {
      margin-top: 30px;
      font-size: 20px;
      color: #333;
    }
  </style>
</head>
<body>
  <h1>Bent u bereid om een kwartier te wandelen naar Sporting Hasselt?</h1>
  <button class="ja" onclick="stem('ja')">Ja</button>
  <button class="nee" onclick="stem('nee')">Nee</button>

  <div class="resultaat" id="resultaat"></div>

  <script>
    let stemmen = { ja: 0, nee: 0 };

    function stem(keuze) {
      stemmen[keuze]++;
      toonResultaat();
    }

    function toonResultaat() {
      const totaal = stemmen.ja + stemmen.nee;
      const jaPerc = totaal ? ((stemmen.ja / totaal) * 100).toFixed(1) : 0;
      const neePerc = totaal ? ((stemmen.nee / totaal) * 100).toFixed(1) : 0;

      document.getElementById("resultaat").innerHTML = `
        <p>Ja: ${stemmen.ja} stemmen (${jaPerc}%)</p>
        <p>Nee: ${stemmen.nee} stemmen (${neePerc}%)</p>
      `;
    }
  </script>
</body>
</html>
