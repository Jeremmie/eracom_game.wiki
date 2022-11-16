# COMMENT CODER LES CHOIX
- structure code choix



html:

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>projet jeu eracom</title>
    <link rel="stylesheet" href="style.css">
</head>

<body>
    <div class="div_choix">

        <div class="choix choix1">
            <p>Lui donner l'argent</p>
        </div>
        <div class="choix choix2">
            <p>s'enfuir avec son pain au chocolat</p>
        </div>

        <p class="consequence"></p>

    </div>

    <script src="script.js"></script>
</body>

</html>
```



CSS: 

```css
* {
    padding: 0;
    margin: 0;
    box-sizing: border-box;
}

body {
    background-image: url(img/caissier.png);
    background-size: cover;
    background-repeat: no-repeat;
}

.div_choix {
    display: flex;
    flex-direction: row;
    max-width: 90vw;
    justify-content: space-between;
    align-items: center;
    margin: 0, 15vw, 0, 15vw;
}

.choix {
    background-color: red;
    width: 200px;
    height: 200px;
}

.choix p{
    font-size: 2rem;
}		
```



Js : 

```js


const backgroundColor = document.querySelector('body')

const solution1 = document.querySelector('.choix1')
const solution2 = document.querySelector('.choix2')
const consquence = document.querySelector('.consequence')

solution1.onclick = function () {
    backgroundColor.style.backgroundImage = "url('img/yeah.png')";
    solution2.hidden = true
}



solution2.onclick = function () {
    backgroundColor.style.backgroundImage = "url('img/police.png')";
    solution1.hidden = true
}
```


