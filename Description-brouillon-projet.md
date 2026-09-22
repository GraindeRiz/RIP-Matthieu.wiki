Hangboard Interactive 

----------------

Description du projet :

Planche d'escalade comportant des prises connectées modulables. Chaque prise contient son propre module connectable à la board.
Les prises peuvent être achetées en plus pour plus de modularités.
La prise ne serait pas elle même connectée mais bien la vis de fixation pour des facilités de stérilisation et de mise en place.
Les leds suivantes ne s'allument que si la prise précédente est tenue, on ne voit pas toutes les prises éclairées constamment.
Utilisation que des mains pour réussir les parcours.
La planche pourrait être évolutive et permettre d'en connecter d'autres pour étendre la surface d'entrainement.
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

* Stack : 

> Backend
- Node.js
- NestJS ou Express
- TypeScript
- REST API
- Prisma
- PostgreSQL
- JWT / OAuth pour l'authentification
> Mobile
- React Native
- Expo
- TypeScript
- Navigation React Navigation
- Gestion d'état : Zustand / Redux Toolkit
- Base locale : SQLite / AsyncStorage selon les besoins
- Communication avec l'ESP32 : Bluetooth Low Energy
> ESP32
- C/C++
- ESP-IDF ou Arduino Framework
- BLE
- Protocole de communication dédié

* Réflexion :
Il faudrait que l'app stocke localement les routes que l'on télécharge au cas ou il n'y aurait pas de réseau pour contacter l'API.
Le back fait les opérations métier, tandis que le front ne sert qu'a la connexion avec la board et lui envoyer les prises a allumer.

# Electronique :

* Protocol : 
  Utilisation d'un protocole low energy, qui permettrait de ne pas recharger tout le temps. Trouver un moyen de recharger facilement les modules.

* Architecture : 
   * Un seul micro-controlleur qui est relié a des leds qui sont intégré directement dans la board. La prise viendrait se fixer par dessus et aurait un trou au milieu pour laisser passer la lumière.

   * Chaque prise serait indépendante de la board et pourrait être fixée ou l'on veut avec sa propre led dedans.

* Matos : 

eps32 (modele avec wifi et bluetooth), cables, leds multi couleurs, breadboard, batterie ? 
<img width="794" height="454" alt="image" src="https://github.com/user-attachments/assets/f703f7bc-8951-4cef-82dd-0d5931622964" />





 