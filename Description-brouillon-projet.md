Hangboard Interactive 

----------------

Description du projet :

Une planche avec des prises d'escalades vissées fusionnées avec des LEDs afin de  pouvoir modifier les prises allumées ou non ? 
Les leds suivantes ne s'allument que si la prise précédente est tenue, on ne voit pas toutes les prises éclairées constamment.
Utilisation que des mains pour réussir les parcours.
Le but est de pouvoir créer une communauté et de pouvoir choisir les difficultés du blocs choisis.


Matériel nécessaire : 

Planche, prises imprimés en 3D, leds, microcontrolleurs, esp32, breadboard, système de fixation des prises.


# DEV :

* Architecture ;
1. Backend -> Mobiles app -> esp32 -> Led controller -> Led

* Fonctionnalité : 
> Backend
1. Authentification           
2. Utilisateurs              
3. Routes / parcours                       
4. Communauté                 
5. Synchronisation 


> Frontend
1. Interface utilisateur      
2. Gestion des routes         
3. Création de parcours       
4. Profil utilisateur         
5. Entraînements              
6. Statistiques               
7. Communauté                 
8. Stockage local / cache     
9. Communication BLE          
10. Conversion route → LEDs  

