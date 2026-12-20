<img width="1148" height="641" alt="image" src="https://github.com/user-attachments/assets/7d612d80-c1c5-4010-a29d-f57a9606528c" />

-------

Saluuuttt....

Tu y es arrivé 👀

Nice 🤟

Ok, t’es motivé.  
C’est bon, ça.

Je t’ai parlé de bits et de bytes.

En informatique, le bit, c’est un peu ce que l’on peut appeler un `boolean`.  
Un vrai ou faux.

Faux, c’est zéro.  
Vrai, c’est le reste.

Comme un bit, ça n’est jamais seul.

On a 8 bits.

Donc :
- Faux, c’est donc `00000000`
- Vrai, c’est :
  - `10101010`
  - `11111111`
  - `00000001`
  - ...

On va donc jouer à un jeu qui consiste à allumer et éteindre une LED.  
Une petite lumière utilisée dans un projet d’électronique.

Vrai : il y a du courant qui passe (un circuit fermé).  
Faux : le courant est coupé (un circuit ouvert).

Je t’invite à envoyer `00000000` et `00000001` pour voir ce que ça donne avec ton code.

Vas-y, j’attends. ⏲️

-----------------

Ok, tu viens d’allumer et d’éteindre la lampe.

Pour passer au niveau suivant, il faut que tu fasses clignoter la LED 3 fois en moins d’une seconde.  
Mais pas trop vite, car le jeu doit voir que la lumière clignote.

Je vais te passer deux ou trois codes pour faire attendre ton programme dans différents langages.  
Je te laisse faire la suite 😘

**Python:**
```python
import time
time.sleep(0.5)
```

**C#:**
```csharp
Thread.Sleep(500);
```

**Unity:**
```csharp
yield return new WaitForSeconds(0.5f);
```

**Godot:**
```gdscript
await get_tree().create_timer(0.5).timeout
```

**Rust:**
```rust
std::thread::sleep(std::time::Duration::from_millis(500));
```

----------

**AI Prompt:**
```
Comment puis-je faire attendre le langage {Ajoute ton langage ici} pendant n millisecondes ?
```

**Indice de l’exercice :**  
> Faire clignoter la LED 3 fois.

**But de l’exercice :**  
> Apprendre ce qu’est une valeur vrai ou faux, que l’on appelle un boolean, et apprendre à faire attendre son code.
