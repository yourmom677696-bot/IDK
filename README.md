<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>20 Questions Game</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #111;
      color: #fff;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
    }
    .box {
      text-align: center;
      max-width: 600px;
    }
    button {
      font-size: 20px;
      padding: 15px 30px;
      margin: 10px;
      cursor: pointer;
      border: none;
      border-radius: 8px;
    }
    .yes { background: #2ecc71; }
    .no { background: #e74c3c; }
  </style>
</head>
<body>

<div class="box" id="game"></div>

<script>
  const game = document.getElementById("game");

  const nodes = {
    start: {
      text: "Q1: Is it a living thing?",
      yes: "human",
      no: "physical"
    },
    human: {
      text: "Q2: Is it a human?",
      yes: "answer_human",
      no: "animal"
    },
    animal: {
      text: "Q3: Is it an animal?",
      yes: "answer_animal",
      no: "plant"
    },
    plant: {
      text: "Q4: Is it a plant?",
      yes: "answer_plant",
      no: "other_living"
    },
    physical: {
      text: "Q5: Is it a physical object?",
      yes: "manmade",
      no: "digital"
    },
    manmade: {
      text: "Q6: Is it man-made?",
      yes: "answer_object",
      no: "answer_natural"
    },
    digital: {
      text: "Q7: Is it digital?",
      yes: "answer_digital",
      no: "answer_concept"
    },

    // ANSWERS
    answer_human: { text: "ANSWER: A human / person" },
    answer_animal: { text: "ANSWER: An animal" },
    answer_plant: { text: "ANSWER: A plant" },
    other_living: { text: "ANSWER: Other living thing" },
    answer_object: { text: "ANSWER: A man-made object" },
    answer_natural: { text: "ANSWER: A natural object" },
    answer_digital: { text: "ANSWER: Digital / AI / software" },
    answer_concept: { text: "ANSWER: Idea / concept" }
  };

  function show(node) {
    const n = nodes[node];
    let html = `<h1>${n.text}</h1>`;

    if (n.yes && n.no) {
      html += `
        <button class="yes" onclick="show('${n.yes}')">YES</button>
        <button class="no" onclick="show('${n.no}')">NO</button>
      `;
    } else {
      html += `<br><button onclick="show('start')">Start Over</button>`;
    }

    game.innerHTML = html;
  }

  show("start");
</script>

</body>
</html>
