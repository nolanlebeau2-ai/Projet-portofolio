**Etape de l'arborescence**
-

 - Creation de l'arborescence réglementaire

**Etape de recherche**
-
    
- Recherche d'exemple de portofolio pour avoir une idée de structure
- Parti sur un thème dans le style Apple avec Liquid Glass

**Code HTML de l'index**
- 
- Début du codage de l'index.html -> Page d'accueil
- Recherche des codes html et css pour le style Apple

    ``` 
    CSS :
    font-family: -apple-system, BlinkMacSystemFont, "SF Pro Display", "Segoe UI", Arial, sans-serif;

    background: linear-gradient(90deg, white, #9ec5ff);

    -webkit-background-clip: text;

    background-clip: text;
    
    color: transparent;

    HTML :
    <section class="fenetre">
        <div class="barre">
            <span class="point rouge"></span>
            <span class="point jaune"></span>
            <span class="point vert"></span>
        </div>
    ```
    
- Ajout d'une barre de navigation style Apple

- Liaison des pages index, cv, réalisations et contact

**Mise en forme avec le css**
-

-   mise en forme Apple avec Liquid Glass
-   Fond de la page en accord avec la thématique
-   Calibrage des éléments (header,nav,"class")
---
**Code HTML de réalisations**
-
-   Début du codage de la page realisations.html -> Présentation de mes projets personnels

-   Même mise en forme que la page d'accueil

-   Séparation de la page en 4 articles :

    ```
    <article class="article">
            <h2>Configuration de PDU</h2>
            <img src="img/pdueaton.png">
            <p>Description du projet : Configuration de PDU Eaton G4, avec amélioration des Firmwares + adressage d'IP fixe</p>
        </article>
    ```
**CSS de réalisations**
-
-   Conservation du style du body de l'index

-   Création de section distincte pour chaque projet
---