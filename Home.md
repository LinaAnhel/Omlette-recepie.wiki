<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <link rel="preconnect" href="https://fonts.googleapis.com" />
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
    <link
      href="https://fonts.googleapis.com/css2?family=Outfit:wght@100..900&family=Young+Serif&display=swap"
      rel="stylesheet"
    />
    <link
      rel="icon"
      type="image/png"
      sizes="32x32"
      href="images/favicon-32x32.png"
    />
   <style>
body {
  background-color: rgb(243, 230, 216);
  padding: 40px 40px 40px 40px;
  font-family: "Outfit";
  font-weight: 400px;
  font-size: 16px;
  color: hsl(30, 10%, 34%);
}

.main {
  padding-left: 40px;
  border-radius: 1%;
  width: 1200px;
  background-color: hsl(208, 100%, 97%);
  box-sizing: border-box;
  margin: 0 auto;
}

.omelette-img {
  border-radius: 1%;
  width: 1120px;
  margin: 0 auto;
  margin-top: 40px;
  margin-bottom: 40px;
}

h1,
h2 {
  font-family: "Young Serif";
}

h2 {
  color: hsl(14, 45%, 36%);
}

.recipe-title {
  font-weight: 600px;
  color: hsl(24, 5%, 18%);
  margin-bottom: 40px;
}

p {
  margin-bottom: 40px;
}

.prep-time {
  border-style: solid;
  border-color: hsl(330, 100%, 98%);
  box-sizing: border-box;
  border-radius: 2%;
  padding-left: 40px;
  padding-top: 20px;
  padding-bottom: 20px;
  padding-right: 40px;
  background-color: hsl(330, 100%, 98%);
  margin-right: 40px;
  margin-bottom: 40px;
}

h3 {
  color: hsl(332, 51%, 32%);
}

.prep-time-list {
  padding-left: 20px;
}

li {
  padding-bottom: 10px;
}

.preptime-list-li {
  padding-left: 20px;
}

.bold-text {
  font-weight: bold;
}

hr {
  margin-right: 40px;
  color: hsl(24, 5%, 18%);
}

.nutrition {
  text-align: left;
  border-bottom: 1px;
  align-content: center;
  border-bottom: 1px;
  margin-left: 400px;
  width: 200px;
}

.nutrition tr {
  padding-bottom: 32px;
}

.attribution {
  margin-top: 80px;
  margin-bottom: 40px;
}

td {
  color: hsl(14, 45%, 36%);
  font-weight: bold;
}

th {
  font-weight: normal;
}

   </style>
    <title>Frontend Mentor | Recipe page</title>
  </head>

  <body>
    <div class="main">
      <img
        class="omelette-img"
        src="images/image-omelette.jpeg"
        alt="omelette"
      />
      <h1 class="recipe-title">Simple Omelette Recipe</h1>
      <p>
        An easy and quick dish, perfect for any meal. This classic omelette
        combines beaten eggs cooked to perfection, optionally filled with your
        choice of cheese, vegetables, or meats.
      </p>
      <div class="prep-time">
        <h3>Preparation time</h3>
        <ul class="prep-time-list">
          <li>
            <span class="bold-text">Total:</span> Approximately 10 minutes
          </li>
          <li><span class="bold-text">Preparation:</span> 5 minutes</li>
          <li><span class="bold-text">Cooking:</span> 5 minutes</li>
        </ul>
      </div>
      <h2>Ingredients</h2>
      <ul>
        <li>2-3 large eggs</li>
        <li>Salt, to taste</li>
        <li>Pepper, to taste</li>
        <li>1 tablespoon of butter or oil</li>
        <li>
          Optional fillings: cheese, diced vegetables, cooked meats, herbs
        </li>
      </ul>
      <hr />
      <h2>Instructions</h2>
      <ol>
        <li>
          <span class="bold-text">Beat the eggs:</span> In a bowl, beat the eggs
          with a pinch of salt and pepper until they are well mixed. You can add
          a tablespoon of water or milk for a fluffier texture.
        </li>
        <li>
          <span class="bold-text">Heat the pan:</span> Place a non-stick frying
          pan over medium heat and add butter or oil.
        </li>
        <li>
          <span class="bold-text">Cook the omelette:</span> Once the butter is
          melted and bubbling, pour in the eggs. Tilt the pan to ensure the eggs
          evenly coat the surface.
        </li>
        <li>
          <span class="bold-text">Add fillings (optional):</span> When the eggs
          begin to set at the edges but are still slightly runny in the middle,
          sprinkle your chosen fillings over one half of the omelette.
        </li>
        <li>
          <span class="bold-text">Fold and serve:</span> As the omelette
          continues to cook, carefully lift one edge and fold it over the
          fillings.
        </li>
        <li>
          <span class="bold-text">Enjoy:</span> Serve hot, with additional salt
          and pepper if needed.
        </li>
      </ol>
      <hr />
      <h2>Nutrition</h2>
      <p>
        The table below shows nutritional values per serving without the
        additional fillings.
      </p>
      <table class="nutrition">
        <tr>
          <th scope="col">Calories</th>
          <td></td>
          <td>277kcal</td>
        </tr>
        <tr>
          <th scope="col">Carbs</th>
          <td></td>
          <td>0g</td>
        </tr>
        <tr>
          <th scope="col">Protein</th>
          <td></td>
          <td>20g</td>
        </tr>
        <tr>
          <th scope="col">Fat</th>
          <td></td>
          <td>22g</td>
        </tr>
      </table>
      <hr />
      <div class="attribution">
        Challenge by
        <a href="https://www.frontendmentor.io?ref=challenge" target="_blank"
          >Frontend Mentor</a
        >. Coded by <a href="#">Your Name Here</a>.
      </div>
      <br />
    </div>
  </body>
</html>
