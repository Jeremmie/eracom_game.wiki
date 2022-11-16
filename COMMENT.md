# Barba js

[[Barba.js](https://barba.js.org/docs/getstarted/intro/)](https://barba.js.org/docs/getstarted/intro/) permet de faire des transitions entre les pages en rechargeant que l'endroit sélectionné.



structur basique d'un fichier avec barba: 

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



CSS: 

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



javascript: 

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

**<body data-barba="wrapper">** = animation de transition

 **<span data-barba="container" data-barba-namespace="home">** = contient le code qui va changer de page en page