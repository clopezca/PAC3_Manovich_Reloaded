# PAC3: Manovich Reloaded

### Arts visuals, música i matemàtiques: dos casos d'hibridació

Autora: Carolina López Casanova

Data: 18/12/2026

---

## Plantejament

Quan Manovich va escriure _El software toma el mando_, la multimèdia ja s'havia tornat tan habitual que el terme, diu, "perdió su relevancia" (Manovich, 2013, cap. 3). El que li interessava era una fase nova: "la hibridación de los medios". La diferència és important. A la multimèdia, els mitjans conviuen un al costat de l'altre i es consumeixen per torns: primer llegim, després mirem (Adell, 2024). A la hibridació, les tècniques de mitjans diferents es combinen i en surt una cosa nova. Manovich la defineix com "la capacidad de combinar técnicas previamente incompatibles de distintos medios" (Manovich, 2013, cap. 3).

Abans del programari, aquesta combinació no era possible, perquè cada tècnica depenia d'un material i d'unes eines concretes: "Dado que las técnicas de medios formaban parte de un hardware incompatible y muy específico, esto impedía su hibridación" (Manovich, 2013, cap. 4). Amb la simulació en programari, els materials es converteixen en estructures de dades i les eines, en algorismes. D'aquí sorgeix la definició que guia aquest assaig: "Medio = algoritmos + una estructura de datos" (Manovich, 2013, cap. 4).

Els dos casos que analitzo no apareixen al llibre i tenen a veure amb una relació que sempre m'ha interessat: la de les arts visuals, la música i les matemàtiques. Per comprovar si són híbrids, em fixo en dos llocs on es pot produir la fusió: en les dades, és a dir, en com l'obra representa i transforma allò que mostra, i en la interfície, és a dir, en com hi naveguem i hi interactuem.

---

## Redescobrint la hibridació: cas 1 · Open Brush

![Escena nocturna pintada en 3D amb Tilt Brush: arbres, una lluna rosa i partícules de llum](img/open-brush-01.png)

_«[Dreamy place](https://icosa.gallery/view/fQf265AV_af)», d'[Alice S](https://icosa.gallery/user/3paEtFg0r9q) (2020), pintada amb Tilt Brush, el programari del qual deriva Open Brush. Captura del visor d'Icosa Gallery. Llicència [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/deed.ca)._

Open Brush és una aplicació de realitat virtual per pintar a l'espai. Amb unes ulleres i els comandaments a les mans, cada gest deixa un traç que queda suspès a l'aire i que es pot rodejar, travessar o mirar des de sota. És la continuació comunitària de Tilt Brush, l'aplicació de Google, però els seus antecedents són més antics: el 1963, Ivan Sutherland ja dibuixava imatges interactives a la pantalla amb un llapis òptic al Sketchpad (Gea, 2022). Seixanta anys després, el llapis s'ha convertit en un comandament i la pantalla, en una habitació.

A primera vista podria semblar que Open Brush només simula la pintura. Però Manovich adverteix que "simular un medio en software significa simular sus herramientas e interfaces, más que su 'material'" (Manovich, 2013, cap. 4). Open Brush conserva el gest i el pinzell, però no el llenç: el material ha desaparegut, i per això la pinzellada ja no necessita cap superfície. El traç ja no depèn del pinzell, l'aigua i el paper: "viene determinado únicamente por un algoritmo" (Manovich, 2013, cap. 4).

Aquí apareix la hibridació. Manovich considera els gràfics 3D un mitjà nou perquè permeten "representar una estructura tridimensional del mundo, en vez de limitarnos a capturar una imagen en perspectiva del mundo" (Manovich, 2013, cap. 5). Amb Open Brush, la pintura fa aquest mateix salt: ja no cal projectar l'espai sobre un pla amb la perspectiva, perquè el traç es dibuixa directament a l'espai. El gest descriu una corba i el programari li dona volum al llarg del recorregut, una operació que s'assembla a l'extrusió, una de les tècniques del 3D que, segons Manovich, "antes no estaban a nuestro alcance" (Manovich, 2013, cap. 4). Eines com el Multi-Mirror, que multiplica cada traç segons regles de simetria (CG Channel, 2024), fan visible la base matemàtica: cada gest és un conjunt de coordenades que el programari pot reflectir, girar o repetir.

No és una simple suma de mitjans. Manovich parla de remescla profunda quan es combinen "no tan solo el contenido de distintos medios, sino también sus técnicas más básicas, métodos de trabajo y vías de representación y de expresión" (Manovich, 2013, cap. 5). A Open Brush, una tècnica de la pintura, el pinzell, passa a treballar amb els mètodes de l'escultura i del 3D. Dels dos llocs on es pot produir la fusió, Open Brush destaca sobretot en la interfície: el comandament fa de pinzell i l'espectador camina dins de l'obra, una experiència que no existia ni en la pintura ni en l'escultura.

Open Brush és, a més, un cas de cultura oberta. El 2021, Google va deixar de desenvolupar Tilt Brush, en va alliberar el codi amb llicència Apache 2.0 i va arxivar el repositori (Thacker, 2022). La comunitat en va fer un fork, i avui la Icosa Foundation el manté a GitHub (Icosa Foundation, s. d.). Manovich ja apuntava aquest mecanisme: a la cultura del programari, les tècniques també viatgen a través del codi, cada cop més en biblioteques de codi obert, una transmissió que "presenta un paralelismo directo con el código genético" (Manovich, 2013, cap. 4). Als anys noranta, fer un fork es considerava una pràctica negativa; amb Git es va convertir en la manera habitual de proposar canvis sense demanar permís (McMillan, 2012). Aquí el fork no competeix amb l'original: el rescata, i compleix les 5R de Wiley que recull Gea (2022).

> Repositori: [icosa-foundation/open-brush](https://github.com/icosa-foundation/open-brush)

---

## Redescobrint la hibridació: cas 2 · Kandinsky

![Dibuix fet a Kandinsky, de Chrome Music Lab: línies i formes sobre el llenç](img/kandinsky-01.png)

_Captura pròpia de [Kandinsky](https://musiclab.chromeexperiments.com/Kandinsky/), de Chrome Music Lab (Google, 2016)._

Kandinsky és un dels experiments de Chrome Music Lab, el conjunt d'eines web que Google va presentar el març del 2016 per explorar com funciona la música (Google, 2016). La proposta és senzilla: dibuixes al llenç, prems el botó de reproducció i el dibuix sona. La posició de cada traç decideix quines notes se senten, i algunes formes es converteixen en cares que canten (Active Theory, s. d.).

El nom té una ironia que el mateix Manovich ajuda a veure. Al llibre, el pintor apareix com a exemple del modernisme que va intentar "reducir todos los medios a sus cualidades singulares": el 1919, Kandinsky va publicar dos articles, "Sobre el punto" i "Sobre la línea", per construir un llenguatge pictòric fet només d'elements geomètrics bàsics (Manovich, 2013, cap. 4). Un segle després, l'eina que porta el seu nom agafa precisament el punt i la línia i els fa sonar. El vincle entre art i matemàtiques tampoc és nou en el món digital: als anys seixanta, pioners com Georg Nees, Manfred Mohr o Michael Noll ja generaven dibuixos programats amb tècniques de modularitat, recurrència i aleatorietat (Gea, 2022). La diferència és que a Kandinsky no cal programar.

Per entendre per què és un cas d'hibridació, cal mirar-lo per dins. En un programa de dibuix habitual, el llenç és una matriu de píxels. Kandinsky funciona d'una altra manera: cada línia es desa com una malla independent, formada per una sèrie de punts, dins d'una escena WebGL (Active Theory, s. d.). S'acosta més a l'altra estructura de dades que Manovich descriu per a la imatge, la vectorial, que "consta de una serie de líneas y formas definidas por unas ecuaciones matemáticas" (Manovich, 2013, cap. 4). Com que la línia és un conjunt de punts i no una taca de color, el programa la pot llegir de dues maneres: com a dibuix i com a partitura.

Aquí la definició "Medio = algoritmos + una estructura de datos" es fa evident. Manovich la il·lustra amb una comparació: les estructures de dades serien els substantius i els algorismes, els verbs (Manovich, 2013, cap. 4). A Kandinsky hi ha un sol substantiu, la línia, i dos verbs: dibuixar i sonar. És el que descriu quan explica que "la misma estructura de datos puede compartirse en múltiples simulaciones de medios, pero al menos algunos de los algoritmos serán exclusivos de cada medio" (Manovich, 2013, cap. 4).

No és una simple conversió. Adell (2024) recorda que, quan escanegem un text, el resultat ja no és text sinó imatge, i perdem la possibilitat d'editar les lletres. A Kandinsky això no passa: la línia continua sent un dibuix que podem esborrar o refer, i alhora sona. Els dos mitjans conviuen en el mateix objecte, no un al costat de l'altre com a la multimèdia.

Dels dos llocs on es pot produir la fusió, Kandinsky destaca sobretot en les dades: el traç es converteix en so. També n'hi ha en la interfície, perquè el llenç funciona alhora com a instrument. I recorda l'espiral del pensament creatiu de Resnick que recull Gea (2022): imaginar, crear, jugar, compartir i tornar a imaginar. Dibuixes, escoltes, canvies una línia i tornes a escoltar.

---

## Reflexió final

Si Manovich escrivís avui una segona edició del llibre, potser no ho faria en un volum tancat, sinó en un repositori com aquest, que es pot copiar, corregir i ampliar. Els dos casos mostren la mateixa idea: quan els materials es converteixen en dades, les tècniques es poden combinar. Com diu Manovich, "esta cartografía de muchos a uno, de materiales físicos a estructuras de datos, es una de las condiciones que permite la hibridación de las técnicas de medios" (Manovich, 2013, cap. 4). Però la hibridació no porta a un sol mitjà que ho absorbeixi tot. Per a Manovich, l'evolució dels mitjans en l'era del programari porta a la diversitat: "más especies, no menos" (Manovich, 2013, cap. 5). Open Brush i Kandinsky en són dues: una pinta l'espai i l'altra fa sonar el dibuix. I com que el programari no és mai un objecte acabat, "en cualquier momento pueden agregarse nuevas técnicas" (Manovich, 2013, cap. 4). Aquest README, que també és un fork, segueix la mateixa lògica.

---

### Referències i bibliografia

- Active Theory. (s. d.). "Chrome Music Lab: Making "Kandinsky"". **Medium**. [Enllaç](https://medium.com/@activetheory/chrome-music-lab-making-kandinsky-7de5ab04f4fe)

- Adell, Ferran. (2024). **Fonaments i evolució de la multimèdia**. Barcelona: Universitat Oberta de Catalunya.

- CG Channel. (2024). "Open Brush 2.8 is available". [Enllaç](https://www.cgchannel.com/?p=155191)

- Gea, Miguel. (2022). "Herramientas y metodología crowdsourcing para la participación y creación colectiva de conocimiento abierto". A J. Alberich i D. Sánchez-Mesa (eds.), **Transmedialización y crowdsourcing en la cultura mediática contemporánea** (pp. 35-57). Granada: Editorial Universidad de Granada. [Versió Creative Commons](https://mgea.github.io/CCpapers/#/MetodologiaCrowdsourcing/)

- Google. (2016). "Introducing Chrome Music Lab". **The Keyword**. [Enllaç](https://blog.google/products/chrome/introducing-chrome-music-lab/)

- Icosa Foundation. (s. d.). **open-brush** [repositori]. GitHub. [Enllaç](https://github.com/icosa-foundation/open-brush)

- Manovich, Lev. (2013). **El Software toma el mando**. Barcelona: Editorial UOC.

- McMillan, Robert. (2012). "Lord of the Files: How GitHub Tamed Free Software (And More)". **Wired**.

- Thacker, Jim. (2022). "Download free virtual reality 3D sketching app Open Brush". **CG Channel**. [Enllaç](https://www.cgchannel.com/2022/02/download-free-virtual-reality-3d-sketching-app-open-brush/)

### Ús de la intel·ligència artificial

En aquest treball he fet servir ChatGPT com a suport per revisar la correcció lingüística de l’assaig.

---

Llicència: material Creative Commons desenvolupat sota llicència [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.ca). Les imatges de tercers conserven la seva llicència original, indicada al peu de cadascuna.

Estructura basada en la plantilla [PEC3_Manovich_Reloaed](https://github.com/mgea/PEC3_Manovich_Reloaed) de Miguel Gea (2021), amb llicència MIT.
