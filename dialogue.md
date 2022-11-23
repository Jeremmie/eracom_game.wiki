html:

    <div style="height: 50vh; margin: auto; padding: 0; width: 40rem; ">
        <img src="maxim.PNG" alt="" class="perso" >
    </div>

    <div class="parler">
        <h1>
            he salut l'ami j'ai une requête à te demander, tu penses que ce serait possible de me faire une petite instru pour mon prochain son? tu serais un vrai ange si tu me viens en aide!
        </h1>
    </div>

    <div class="div_choix">
        <div class="choix choix1">
            <p>oui, pourquoi pas</p>
        </div>
        <div class="choix choix2">
            <p>ouais! de ouf seven sin! je te kiff grave mec</p>
        </div>
    </div>


css:

p{
    animation: transitionBoutonIn 5s;
}
@keyframes transitionBoutonIn {
    from {
        opacity: 0;
    }

    to {
        opacity: 1;
    }
}

h1 {
    animation-duration: 3s;
    animation-name: slidein;
  }
  
  @keyframes slidein {
    from {
      margin-left: 100%;
      width: 100%;
      opacity: 0;
    }
  
    to {
      margin-left: 0%;
      width: 100%;
      opacity: 1;
    }
  }

.perso{
    animation: transitionIn 2s;
}

@keyframes transitionIn {
    from {
        opacity: 0;
        
        margin-left: -100%;
    }

    to {
        opacity: 1;
       
        margin-left: 0%;
    }
}



h1{
    font-size: 2rem;
    font-weight: 100;
}

body{
    background-image: url("couloir.png");
    background-repeat: no-repeat;
    background-size: 100%;
}
.parler{
    position: relative;
    background-color: white;
    border: 10px black solid;
    padding: 1rem 5rem ;
    font-size: 2rem;
    width: 80vw;
    height: 10rem;
    margin-left: 5.5rem;
    z-index: 10;
}

.div_choix {
    display: flex;
    flex-direction: row;
    justify-content: space-around;
    margin: auto;
    
}

.choix {
    
    margin-top: 5rem;
    background-color: rgb(221, 229, 255);
    border: 5px black solid;
    padding: 0rem 1rem ;
}

.choix p{
    font-size: 2rem;
}

.choix:hover{
    background-color: rgb(177, 184, 206);

}

.perso{
    width: 100%;
    z-index: -10;
    margin: auto;
    display: block;
    box-sizing: border-box;
}