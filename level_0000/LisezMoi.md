<img width="1170" height="641" alt="image" src="https://github.com/user-attachments/assets/8c06a624-451c-4cee-97cd-a04a13163ff9" />

-------------

# Bienvenue à toi 🥳

Si tu ne sais pas parler anglais, c'est que tu es débutant.    
Et que tu es jeune 😜      

Mes explications seront donc plus faciles et plus directes.     

Si tu veux apprendre plus, n'hésite pas à lire la version anglaise.     
    
Allons apprendre à coder.     


> Ne vous empêchez pas d’utiliser l’IA pour apprendre.
> C’est un très bon professeur si vous lui posez des questions.
> Mais je vous invite à pratiquer le code.
> Le cerveau est un muscle qui a besoin d’être entraîné pour retenir.

**Télécharger le jeu:**
https://github.com/EloiStree/CodeLabTV/releases

**Code du jeu:**
https://github.com/EloiStree/CodeLabTV     
_Si vous voulez voir comment je l’ai créé._   

------------------

Le but de mon jeu est de te faire pratiquer le code 🧑‍💻 en apprenant un peu sur la robotique 🤖  

Il existe des centaines de langages : Python, C#, C++, Javascript, Rust, ...  
Mais ils ont tous les mêmes concepts de base.  

Si tu en connais un, tu peux lire/écrire les autres avec l'aide d'une IA.  

Je t'invite à en choisir un Pokémon 🐦‍🔥  
Choisis judicieusement 😋.  

Si tu veux apprendre un langage pour les 10-20 années à venir : Rust (difficile)  
Si tu veux travailler avec Unity : C#  
Si tu veux faire des jeux Roblox ou des addons Warcraft : LUA  
Si tu veux faire de la robotique : Rust ou C++  
Si tu veux faire du code rapide à coder mais lent à exécuter : Python  
Si tu veux travailler chez Google 🧨 : C++ ou Rust  
Si tu veux faire des sites web : Javascript, Typescript ou Rust  
Si tu veux faire des jeux moddables : GDScript.  
Si tu ne sais pas quoi choisir : Python  



**Indice de l'exercice :**  
> Envoie un message "Hello World" en texte au jeu  


**But de l'exercice :**  
> La qualité première d'un codeur est de savoir chercher sur Internet la documentation, que ce soit avec Google ou en utilisant des IA. On passe notre vie à étudier et à se documenter. Des fois, c'est aussi simple que de lire un manuel.  


🪄 Il faut s'imaginer un magicien dans sa tour.     
On passe des jours à lire des grimoires et à pratiquer des potions.     
Et quand on sort de notre tour, on sait faire des boules de feu 🔥    
Ici, nous, on saura faire des robots 🤖 et des jeux 🕹️    

-------------

# Prompt

Un prompt, c'est une question à poser à l'IA.

Tu peux, par exemple, copier ce message pour obtenir des informations sur la manière de résoudre l'exercice, puis discuter avec une IA du sujet.

> Comment envoie-t-on des messages texte à l'adresse IP {ajouter l'adresse affichée dans le jeu} et au port {ajouter le port affiché dans le jeu} via UDP avec le langage {ajouter le langage que vous avez choisi}. Le texte est "Hello World"

# Manuel

Pour parler avec le jeu, il faut lui envoyer des messages.  
Exemple : "10101101111101100101010111101101"  

Zéro et un, c'est ce que l'on appelle un bit.  
Et si vous en utilisez plusieurs, c'est un groupe (tableau) de bits.  

Les ordinateurs fonctionnent avec des groupes de 8 bits.  
Ce que l'on appelle un byte.  
Exemple : "10101101 11110110 01010101 11101101"  

Si je veux vous dire bonjour ("hi" en anglais),   
ça donnerait : "01101000 01101001"  

Vous pouvez tester cela ici :    
https://www.rapidtables.com/convert/number/ascii-to-binary.html  

Ça vient des vieilles années 1970-1980 avec un concept appelé ASCII / UTF-8 :  
<img width="400" height="400" alt="image" src="https://github.com/user-attachments/assets/e4b5ac07-33e0-4d0c-944b-dd73acba01d0" />

On va jouer avec les bits et les bytes dans l'exercice suivant.  
Nous, on veut juste envoyer les messages "Hello World"  


---------

On va donc utiliser le code d'autres personnes qui connaissent ce que sont ASCII, les bytes et l'envoi de messages sur le réseau.
Essayons en Python.

Je vous donnerai une redirection pour tous les langages en bas de page.  

On veut envoyer un text à une application, ici notre jeu.  
C'est ce que l'on appelle le réseau : transporter des messages entre ordinateurs et applications.  

On utilise donc le code d'un développeur qui sait ce qu'est le réseau.  

``` py
import socket
```

----

Ce dont ce gars a besoin pour transporter votre message, c'est de savoir : sur quel ordinateur ?  
C'est ce que l'on appelle l'adresse IPv4.  
``` py
import socket
quel_ordinateur = "127.0.0.1"
```

On a créé un tiroir `quel_ordinateur` et on y stocke un texte avec l'adresse.  
Elle est affichée sur l'écran du jeu dans le niveau 0.  

Remplacez 127.0.0.1 par l'adresse affichée.  

---- 

Ce dont le gars a besoin, c'est de savoir à quelle application on envoie le message.  
Et mon jeu a dit : "C'est le port 2501" (affiché sur l'écran).  

Préparons ça.  
``` py
import socket
quel_ordinateur = "127.0.0.1"
quel_application = 2501
```
Comme c'est un chiffre, on n'a pas besoin des "" ("je suis un texte").  

----------


Ce que l'on veut envoyer comme message, c'est "Hello World".  

``` py
import socket
quel_ordinateur = "127.0.0.1"
quel_application = 2501
le_message="Hello World"
```
Mais en format binaire (des uns et des zéros par groupes de 8 bits).  
On va demander à un autre gars de convertir ça en UTF-8.  


``` py
import socket
quel_ordinateur = "127.0.0.1"
quel_application = 2501
le_message="Hello World"
le_message_en_utf8= "Hello World".encode("utf-8")
```

Il ne reste plus qu'à lui envoyer un message.  
Pour le moment, ne cherchez pas à comprendre ce que ça veut dire, mais ça ressemble à ça :  

``` py
def envoyer_du_binaire(message_en_byte):
    with socket.socket(socket.AF_INET, socket.SOCK_DGRAM) as client:
        client.sendto( message_en_byte , ("127.0.0.1",2501) )
```



Ça donnerait cela en solution :  
``` py
import socket
quel_ordinateur = "127.0.0.1"
quel_application = 2501
le_message = "Hello World"
le_message_en_utf8 = le_message.encode("utf-8")

def envoyer_du_binaire(message_en_byte):
    with socket.socket(socket.AF_INET, socket.SOCK_DGRAM) as client:
        client.sendto(
            message_en_byte,
            (quel_ordinateur, quel_application)
        )
        
envoyer_du_binaire(le_message_en_utf8)
```

OK, OK... On est d'accord, mais comment fait-on pour le faire "exécuter" ?  
Bah, il nous faut un exécuteur.  
Un interpréteur.  

Allons installer ça sur votre ordinateur.  

Allons sur le site de Python :  
https://www.python.org/downloads/
  
Et on va télécharger la version dont on a besoin.  
<img width="485" height="180" alt="image" src="https://github.com/user-attachments/assets/53b49aed-3345-477a-bf9b-91bde09f59d9" />    
Ici, Windows dans mon exemple.     
https://www.python.org/downloads/windows/     

Il nous faut la version 64 bits qui s'installe toute seule.  
<img width="390" height="283" alt="image" src="https://github.com/user-attachments/assets/c50a72e6-52f4-4be5-bcec-0e7403aceebd" />    

Et c'est parti pour installer Python.  

Exemple de comment on fait sur Windows :  
https://youtu.be/PFDzg7kq8Tk?t=180  

Des tutoriels sur YouTube : `install python debutant windows`        
https://www.youtube.com/results?search_query=insall+python+debutant     


Je vous conseille d'installer Visual Studio Code pour apprendre à coder :  
https://code.visualstudio.com/  

Je vais arrêter le tutoriel écrit ici.  
Car maintenant, c'est à vous d'assembler les derniers bouts du puzzle.  

Je vais faire une vidéo de solution pour vous montrer si vous n'y arrivez pas.  


**Note pour la suite:**   
Il y a une solution à tous les niveaux ici :       
https://github.com/EloiStree/SolutionCodeLabTV       
(Mais ne l'utilisez que si vous êtes perdu)   

_N'hésitez pas à contribuer en créant un projet de solution sur GitHub dans ton language ;)_   



-----------

# Godot et Python/Rust

Je vous conseille d'apprendre Python. C'est un langage simple à prendre en main, polyvalent et qui a toutes les chances d'être encore utilisé dans 20 ans.  

Pour la suite, mes exemples seront en GDScript, car Godot fonctionne de la même manière sur toutes les plateformes :   
- Linux, macOS, Raspberry Pi, Windows, Android, SteamOS…   

Autre avantage : Godot est très simple à installer.   

**Si votre objectif est d'apprendre à programmer pour en faire votre métier et gagner de l'argent, je vous conseille vivement Rust.**   

C'est le langage que j'aurais choisi si je commençais à apprendre la programmation aujourd'hui.    

J'ai commencé avec Java ☕.   
Une autre époque ! 🤪    

Rust fonctionne particulièrement bien sur ESP32, Arduino et Micro:bit. C'est ce que l'on appelle la programmation embarquée.

C'est un langage exigeant, mais aussi très élégant. Un langage que je trouve particulièrement beau.

*Note : mes étudiants adultes travaillent quant à eux avec C# et Unity.*


# Rendez vous dans le niveau 0001

Je vous laisse travailler.  
On se retourve dans le niveau 1  
Quand vous aurez trouvez comment envoyer le message "Hello World" au jeu  

Dans le langage que vous aurez choisi.

**Niveau suivant:** https://github.com/EloiStree/WikiCodeLabTV/blob/main/level_0001/LisezMoi.md

--------------
  
Envoyez des bytes en:  
- Python sous Visual Studio Code: [-To Add->](https://youtu.be/dQw4w9WgXcQ?list=RDdQw4w9WgXcQ)
- C# Console sur Visual Studio: [-To Add->](https://youtu.be/dQw4w9WgXcQ?list=RDdQw4w9WgXcQ)
- C# sous Unity [-To Add->](https://youtu.be/dQw4w9WgXcQ?list=RDdQw4w9WgXcQ)
- GDScript sous Godot [-To Add->](https://youtu.be/dQw4w9WgXcQ?list=RDdQw4w9WgXcQ)
- Rust
  - Sous Window [-To Add->](https://youtu.be/dQw4w9WgXcQ?list=RDdQw4w9WgXcQ)
  - Sous Ubunty [-To Add->](https://youtu.be/dQw4w9WgXcQ?list=RDdQw4w9WgXcQ)
  - Sous Steam OS [-To Add->](https://youtu.be/dQw4w9WgXcQ?list=RDdQw4w9WgXcQ)
  - Sous Steam OS Machine [-To Add->](https://youtu.be/dQw4w9WgXcQ?list=RDdQw4w9WgXcQ)
  - Sous Steam OS Frame [-To Add->](https://youtu.be/dQw4w9WgXcQ?list=RDdQw4w9WgXcQ)
  - Sous Mac [-To Add->](https://youtu.be/dQw4w9WgXcQ?list=RDdQw4w9WgXcQ)
  - Sous Raspberry Pi [-To Add->](https://youtu.be/dQw4w9WgXcQ?list=RDdQw4w9WgXcQ)
  



