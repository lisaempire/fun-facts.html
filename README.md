<div id="factBox" class="fact-box" aria-live="polite">
  Click the button below to discover a fun fact!
</div>

<button id="getFactBtn" type="button">Get Random Fact</button>

<div id="counter" class="fact-counter">Facts revealed: 0</div>

<script>
  const facts = [
    "Bananas are berries, but strawberries are not.",
    "Honey never spoils — archaeologists found 3,000-year-old honey still edible.",
    "Sharks existed before trees.",
    "Octopuses have three hearts.",
    "A day on Venus is longer than a year on Venus."
  ];

  const factBox = document.getElementById("factBox");
  const getFactBtn = document.getElementById("getFactBtn");
  const counter = document.getElementById("counter");

  let factCount = 0;

  getFactBtn.addEventListener("click", () => {
    const randomFact = facts[Math.floor(Math.random() * facts.length)];
    factBox.textContent = randomFact;
    factCount++;
    counter.textContent = `Facts revealed: ${factCount}`;
  });
</script>