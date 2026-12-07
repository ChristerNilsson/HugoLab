---
title: Elo Calculator
---

Enter, separated by spaces
* your rating
* opponent ratings
* your score

<input type="text" id="INPUT" oninput="calculate()" size=65 value="1600 1700 1800 1750" style="font-size:24px">

|Method|Performance Rating|Comment|
|-|:-:|-|
|[Logistic function](https://en.wikipedia.org/wiki/Logistic_function)     | <div id="LOGISTIC">0</div> | Approximation using 1 / (1 + exp(-x)) |

<script src="index.js"></script>
