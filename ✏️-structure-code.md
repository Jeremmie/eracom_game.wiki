# 📌 COMMENT CODER LES CHOIX
- structure code choix



#### 1️⃣ html:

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



#### 2️⃣ CSS: 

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



#### 3️⃣ Js : 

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


------


# 📌 COMMENT AJOUTER BARBA.JS AU PROJET

[[Barba.js](https://barba.js.org/docs/getstarted/intro/)] permet de faire des transitions entre les pages en rechargeant que l'endroit sélectionné.



structur basique d'un fichier avec barba: 

#### 1️⃣ HTML

```html
<!DOCTYPE html>
<html lang="fr">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>acceuil</title>
</head>

<body data-barba="wrapper">	<!-- <wrapper = animation pour la transition> -->

    <div class="cont-bandes">
        <div class="bande"></div>
        <div class="bande"></div>
        <div class="bande"></div>
        <div class="bande"></div>
        <div class="bande"></div>
        <div class="bande"></div>
        <div class="bande"></div>
        <div class="bande"></div>
        <div class="bande"></div>
        <div class="bande"></div>
    </div>
    <div class="wipe-transition"></div>


    <header>

<!--<contenu normal du header> -->
      
    </header>



    <span data-barba="container" data-barba-namespace="home">	<!--<container est la partie qui va se charger> -->

        <div class="acceuil">

                <h1 class="acceuil_titre_h1">TITRE
                </h1>
          
          <!--<contenu du site ex: mini jeu de julien> -->

        </div>


    <footer>
        <!--<footer> -->
    </footer>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.4.1/gsap.min.js"></script>
    <script src="https://unpkg.com/@barba/core"></script> <!--<script pour charger barba> -->


</body>

</html>
```



#### 2️⃣ CSS: 

```css
/*barba ne demande pas de css, ce code sert à faire l'animation de chargement*/

.cont-bandes {
    width: 100%;
    height: 120vh;
    background: transparent;
    display: flex;
    justify-content: center;
    overflow: hidden;
    position: absolute;
    pointer-events: none;
    /* background: #000; */
    z-index: 500;
}
```



#### 3️⃣ javascript: 

```js
/**
 * ce code sers de base au reste du code js et permet de reload le code js de la prochaine page
 */

barba.init({

    sync: true,

    transitions: [
        // animation de la transition
    ]

})

barba.hooks.enter((data) => {
    modalinit();
    btninit();
});
```



en résumé:



HTML: 

**body data-barba="wrapper"** = animation de transition

 **span data-barba="container" data-barba-namespace="home"** = contient le code qui va changer de page en page