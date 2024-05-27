## Create your own tiled map

### First, the TOML to define your tiles : 

&nbsp;&nbsp;&nbsp;&nbsp;<i>[For TOML syntax](https://github.com/EpitechPromo2028/B-MUL-200-PAR-2-1-myrpg-gustave.delecroix/wiki/How-to-create-Entity)</i>

#### The sprite (required)
&nbsp;&nbsp;&nbsp;&nbsp;To define what image will represent the tile, use keyword `SPRITE`

&nbsp;&nbsp;&nbsp;&nbsp;Add to your TOML: `SPRITE = <path to your texture>`

#### The sound (required)
&nbsp;&nbsp;&nbsp;&nbsp;To define what sound it will make when an entity walk on it, use keyword `SOUND`

&nbsp;&nbsp;&nbsp;&nbsp;Add to your TOML: `SOUND = <path to your sound>`

&nbsp;&nbsp;&nbsp;&nbsp;<i>Accepted sound formats:<br>
&nbsp;&nbsp;&nbsp;&nbsp;ogg, wav, flac, aiff, au, raw, paf, svx, nist, voc, ircam, w64, mat4, mat5 pvf, htk, sds, avr, sd2, caf, wve, mpc2k, rf64<i>

#### The character (required)
&nbsp;&nbsp;&nbsp;&nbsp;To define what character will represent the tile on the map.txt, use keyword `CHAR`

&nbsp;&nbsp;&nbsp;&nbsp;Add to your TOML: `CHAR = <your character>`

#### Exemple
```toml
[GRASS]
SPRITE = "./assets/sprites/exterior/grass.png"
SOUND = "./assets/sounds/grass.wav"
CHAR = "#"
```
### Then, the map builder : 

&nbsp;&nbsp;&nbsp;&nbsp;Create a file where you can place your own tiles with the character given in the TOML

* Exemple of a grass filed
```
##################
##################
##################
##################
##################
##################
##################
##################
```
