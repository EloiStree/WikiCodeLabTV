# Level 0011: Font

<img width="1067" height="600" alt="image" src="https://github.com/user-attachments/assets/3e720c34-a981-44fd-aeb1-9767722b17af" />

## Goal

Profitons des polices de caractères (*fonts*) pour prendre le temps de compter en binaire.

- En base 2 pour l'exercice.
- En bases 4 et 8 pour les plus courageux.

Créons une boucle qui parcourt une liste de caractères ;)

**Par exemple 😋**

```
ÀÁÂÃÄÅÆÇÈÉÊËÌÍÎÏÐÑÒÓÔÕÖ×ØÙÚÛÜÝÞßàáâãäåæçèéêëìíîïðñòóôõö÷øùúûüýþÿĀāĂăĄąĆćĈĉĊċČčĎďĐđĒēĔĕĖėĘęĚěĜĝĞğĠġĢģĤĥĦħĨĩĪīĬĭĮįİıĲĳĴĵĶķĸĹĺĻļĽľĿŀŁłŃńŅņŇňŉŊŋŌōŎŏŐőŒœŔŕŖŗŘřŚśŜŝŞşŠšŢţŤťŦŧŨũŪūŬŭŮůŰűŲųŴŵŶŷŸŹźŻżŽžſƀƁƂƃƄƅƆƇƈƉƊƋƌƍƎƏƐƑƒƓƔƕƖƗƘƙƚƛƜƝƞƟƠơƢƣƤƥƦƧƨƩƪƫƬƭƮƯưƱƲƳƴƵƶƷƸƹƺƻƼƽƾƿǀǁǂǃǄǅǆǇǈǉǊǋǌǍǎǏǐǑ
```

**Exercice :**   
Envoyer le caractère correspondant à la valeur binaire `111110`   
_(avec la police de caractères `vertical_6_bits_b64.ttf`)_    


**Challenge:**
- Compter en base 64 en BRGB.
- Compter en base 256 en BRGBYCPW.

**Pour débloquer le niveau secret :**

Traduisez ce texte :

*(Ajouter plus tard un texte UTF-8 utilisant la compression BRGBYCPW256 pour le text `?v=dQw4w9WgXcQ` )*



Notez que si vous utilisez cette technique avec une matrice de LED, vous pouvez transmettre des informations via une webcam.
Cela se rapproche du concept de **Li-Fi** (Light Fidelity), qui consiste à transmettre des données à l'aide de la lumière.

---

## Fonts

The fonts are stored here:

https://github.com/EloiStree/2024_10_02_gdp_color_telemetry_font

An archive containing the fonts is also included in this folder.

See:

- [font_barcode_fre3of9x.ttf](font_barcode_fre3of9x.ttf)
- [vertical_4_bits_a_to_p.ttf](vertical_4_bits_a_to_p.ttf)
- [vertical_6_bits_b64.ttf](vertical_6_bits_b64.ttf)
- [vertical_8_bits_257.ttf](vertical_8_bits_257.ttf)

You can import and edit these fonts using [FontForge](https://fontforge.org/en-US/).

### Four-bit font

<img width="1861" height="493" alt="image" src="https://github.com/user-attachments/assets/21825110-0e78-4dc7-a894-705916fe254a" />

### Six-bit font

<img width="1858" height="479" alt="image" src="https://github.com/user-attachments/assets/34da5cea-bde2-4085-b551-69fc9f7a17e3" />

### Eight-bit font

<img width="1858" height="814" alt="image" src="https://github.com/user-attachments/assets/a8813217-816a-4fd9-8ff8-4c0db352c9fb" />

---

## Bonus

- Send **4 characters** to count in RGB.
- Send **8 characters** to count in RGBCYP.

I use black as the background and white to mark the screen.

However, if you prefer, you can use **10 characters** to work with black and white.

Let's talk about **Li-Fi** and the transmission of information through light!

There will be secret levels in the future for learners who want to explore this subject further.

For these challenges, you will need a **MiraBox or a webcam**.
