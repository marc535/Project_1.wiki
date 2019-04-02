# DESIGN:
* [Narrative structure](https://github.com/marc535/Project_1/wiki/Design#narrative-structure)
* [Analysis of each level](https://github.com/marc535/Project_1/wiki/Design#analysis-of-each-level)
    * [Difficulty](https://github.com/marc535/Project_1/wiki/Design#-difficulty)
    * [PowerUp/Items](https://github.com/marc535/Project_1/wiki/Design#-powerupsitems)
* [Enemies/Bosses](https://github.com/marc535/Project_1/wiki/Design#-enemiesbosses)
    * [Collision Layout](https://github.com/marc535/Project_1/wiki/Design#-collision-layout)

* [Level analysis](https://github.com/marc535/Project_1/wiki/Design#level-anlysis)
* [Endings](https://github.com/marc535/Project_1/wiki/Design#endings)
* [Gameplay](https://github.com/marc535/Project_1/wiki/Design#gameplay)
* [Characters](https://github.com/marc535/Project_1/wiki/Design#characters)
    * [Gen-an](https://github.com/marc535/Project_1/wiki/Design#gen-an)
    * [Galford](https://github.com/marc535/Project_1/wiki/Design#galford)
    * [Haohmaru](https://github.com/marc535/Project_1/wiki/Design#haohmaru)
    * [Ukyo](https://github.com/marc535/Project_1/wiki/Design#ukyo)
    * [Charlotte](https://github.com/marc535/Project_1/wiki/Design#charlotte)
    * [Tamtam](https://github.com/marc535/Project_1/wiki/Design#tamtam)
    * [Kyoshiro](https://github.com/marc535/Project_1/wiki/Design#kyoshiro)
    * [Hanzo](https://github.com/marc535/Project_1/wiki/Design#hanzo)
    * [Jubei](https://github.com/marc535/Project_1/wiki/Design#jubei)
    * [Wan-fu](https://github.com/marc535/Project_1/wiki/Design#wan-fu)
    * [Nakoruru](https://github.com/marc535/Project_1/wiki/Design#nakoruru)
    * [Earthquake](https://github.com/marc535/Project_1/wiki/Design#earthquake)
* [Non-Playable Characters](https://github.com/marc535/Project_1/wiki/Design#non-playable-characters)
    * [Mamahaha](https://github.com/marc535/Project_1/wiki/Design#mamahaha)
    * [Poppy](https://github.com/marc535/Project_1/wiki/Design#poppy)
    * [Kuroko](https://github.com/marc535/Project_1/wiki/Design#kuroko)
    * [Shiro Tokisada Amakusa](https://github.com/marc535/Project_1/wiki/Design#shiro-tokisada-amakusa)
* [Controls](https://github.com/marc535/Project_1/wiki/Design#controls)

## Narrative Structure:
Shiro Tokisada Amukasa, a very famous Japanese martyr, was killed in 1638 by the Tokugawa Shogunate because of his participation in a revolt in Shimabara. After his death, Shiro is revived as a powerful demon. Shiro is filled with revenge against the Tokugawa Shogunate and unleashes all his dark power against them. Some warriors form around the world(some fictional and some historically accurate) unite to defeat this source of darkness. (Shiro is also a real character that existed in Japan).

## Analysis of each level:

###  -Difficulty: 
There are 4 different options inside the Difficulty selection, going from easier to harder in the following order: 
1. Easy   2.Normal   3 Hard.   4. MVS 

![](https://www.mobygames.com/images/shots/l/105972-samurai-shodown-neo-geo-screenshot-the-microscopical-menu.png)
###  -Powerups/Items:
In Samurai Shodown, whenever you receive damage, you charge a bar called POW (stands for power). When you receive enough damage and the bar is completely charged, the character gets a damage bonus on every attack that it deals. Each character has a different charging rate of the POW bar, that means that some characters charge it faster than others.
Regarding the items, while on a duel, by hitting the enemy there is a chance that he will drop a coin that stays on the floor. By stepping over it, it grants you a total of 3000 points to your total score of the game. There are also items that can be droped randomly from the sky such as meat or bombs. Meat grants you health when you collect it and the bomb explodes, but can be blocked if timed properly.

![](https://vignette.wikia.nocookie.net/samurai-shodown/images/b/b2/POW_icon.png/revision/latest?cb=20150725023714)

## -Enemies/Bosses:
Here the enemies you fight are the other playable characters. Once you choose your characters to play with, the enemy character is selected randomly. The list of the possible enemies is the following: GEN-AN, GALFORD, HAOHMARU, UKYO, CHARLOTTE, TAMTAM, KYOSHIRO, HANZO, JUBEI, WAN-FU, NAKORURU, EARTHQUAKE.

We can also find some bonus levels, where the player has to kill “boxing dummies” as fast as possible to score extra points.

###  -Collision Layout:
Regarding the Collision Layout and hitboxes of the characters there ar two types of hitboxes: Damage and Character. The character ones are defined by squares (represented by the color blue) that encapsulate the character with normally 2 or 3 subdivisions of squares to make it more precise around the body of the character. Once any of both characters attacks, an Attack hitbox is created represented by the color red. If an Attack hitbox “touches” a character hitbox, the character will receive damage corresponding to the attack that hit it. The character hitboxes aren’t static, they change shape depending on the position of the character. Here we can se an example of the Character and Attack hitboxes:

![](http://samurai.mania.cx/ss/kihon/index_earth/_f5A.gif)

We can find all of hundreds of different Hitboxes in this link: http://samurai.mania.cx/ss/index.html

## Level Anlysis:
There are 12 different levels in total and this are notplayed in any order, they are chosen randomly. But every different stage has it's own enemy character that never changes, there are the different levels with their corresponding character:

Charlotte's stage:

![](https://vignette.wikia.nocookie.net/snk/images/6/63/Sscharlottebg.gif/revision/latest/scale-to-width-down/150?cb=20100721093831)

Earthquake stage:

![](https://vignette.wikia.nocookie.net/snk/images/b/b8/Ssearthquakebg.gif/revision/latest/scale-to-width-down/150?cb=20100721093805)

Galford's stage:

![](https://vignette.wikia.nocookie.net/snk/images/2/24/Ssgalfordbg.gif/revision/latest/scale-to-width-down/150?cb=20100721093744)

Genan's stage:

![](https://vignette.wikia.nocookie.net/snk/images/a/a4/Ssgenanbg.gif/revision/latest/scale-to-width-down/150?cb=20100721093718)

Hanzo's stage:

![](https://vignette.wikia.nocookie.net/snk/images/b/b3/Sshanzobg.gif/revision/latest/scale-to-width-down/150?cb=20100721093702)

Haohmaru's Stage:

![](https://vignette.wikia.nocookie.net/snk/images/3/37/Sshaohmarubg.gif/revision/latest/scale-to-width-down/150?cb=20100721093648)

Jubei's Stage:

![](https://vignette.wikia.nocookie.net/snk/images/c/cf/Ssjubeibg.gif/revision/latest/scale-to-width-down/150?cb=20100721093622)

Nakoruru's Stage:

![](https://vignette.wikia.nocookie.net/snk/images/0/01/Ssnakorurubg.gif/revision/latest/scale-to-width-down/150?cb=20100721093555)

Tam Tam's Stage:

![](https://vignette.wikia.nocookie.net/snk/images/4/4d/Sstamtambg.gif/revision/latest/scale-to-width-down/150?cb=20100721093540)

Ukyo's Stage:

![](https://vignette.wikia.nocookie.net/snk/images/5/52/Ssukyobg.gif/revision/latest/scale-to-width-down/150?cb=20100721093524)

Wan-fu's Stage:

![](https://vignette.wikia.nocookie.net/snk/images/a/ae/Sswanfubg.gif/revision/latest/scale-to-width-down/150?cb=20100721093509)

Amakusa's Stage 1:

![](https://vignette.wikia.nocookie.net/snk/images/f/f1/Ssamakusa1bg.gif/revision/latest/scale-to-width-down/150?cb=20100721093453)

Amakusa's Stage 2:

![](https://vignette.wikia.nocookie.net/snk/images/2/2c/Ssamakusa2bg.gif/revision/latest/scale-to-width-down/150?cb=20100721093440)

Amakusa's Stage (Kyoshiro's Ending):

![](https://vignette.wikia.nocookie.net/snk/images/0/0e/Ssamakusa3bg.gif/revision/latest/scale-to-width-down/150?cb=20100721093424)


## Endings
Each character has a unique ending at the end of the game:

### Haohmaru ending:
When Haohmaru beats Amakusa, Oshizu appears. Oshizu is Haohmaru lover. She tells him to stay with her but he can't chose betwen his sword or his women an then he leaves. Then we can see him fighting a random woman.

![](https://raw.githubusercontent.com/albertec1/Samurai-Shodown-Project/master/Design/Endings/Haohmaru.gif)

### Nakoruru's ending:
All of his animal group her and she decides to go back to her home.

![](https://raw.githubusercontent.com/albertec1/Samurai-Shodown-Project/master/Design/Endings/Nakorurur.gif)

### Ukyo Tachibana’s ending:
Some randome young women appear but he ingores them and he goes for his lover and throws her a flower crown.

![](https://raw.githubusercontent.com/albertec1/Samurai-Shodown-Project/master/Design/Endings/Ukyo.gif)

### Galford D. Weller‘s ending:
He destroys Palenque before appearing and then decides to leave with his dogs.

![](https://raw.githubusercontent.com/albertec1/Samurai-Shodown-Project/master/Design/Endings/Galdford.gif)

### Hanzo Hattori’s ending:
Hanzo wants to commit suicide but his younglings stop him because they want to learn his skills.

![](https://raw.githubusercontent.com/albertec1/Samurai-Shodown-Project/master/Design/Endings/Hanzo.gif)

### Jubei Yagyu’s ending:
After defeating the boss he makes fun about how easy was the fight and proceeds to read a note.

![](https://raw.githubusercontent.com/albertec1/Samurai-Shodown-Project/master/Design/Endings/Jubei.gif)

### Charlotte Christine de Colde’s ending:
After defeating the enemy a pidgeon brings a note with the message that the french revolution has started and she goes to Paris.

![](https://raw.githubusercontent.com/albertec1/Samurai-Shodown-Project/master/Design/Endings/Charlotte.gif)

### Wan - Fu’s ending:
After wining he decides that the only thing worth in japan is shushi, so he decides to go back to china.

![](https://raw.githubusercontent.com/albertec1/Samurai-Shodown-Project/master/Design/Endings/Wan%20Fu.gif)

### Tam Tam’s ending:
He brings the magic stone Palanque to his home town and leave it there.

![](https://raw.githubusercontent.com/albertec1/Samurai-Shodown-Project/master/Design/Endings/Tam%20Tam.gif)

### Kyoshiro Senryo’s ending:
He relaices that this is a good place to practice Kabuki and there is a crowd cheering him.

![](https://raw.githubusercontent.com/albertec1/Samurai-Shodown-Project/master/Design/Endings/Kyoshiro.gif)

### Earthquake’s ending:
He stoles all the tresures as this was his main purpose.

![](https://raw.githubusercontent.com/albertec1/Samurai-Shodown-Project/master/Design/Endings/Earthquake.gif)

### Ge-An Shiranui’s ending:
Suddenly An?s wife appears and beggs him to stay with her but he leaves regardles.

![](https://raw.githubusercontent.com/albertec1/Samurai-Shodown-Project/master/Design/Endings/Gen%20An.gif)

# Gameplay:

### How to play the game:

Samurai Shodown is a fighting game, so the premise is really simple, defeat your opponent. By using the different attacks that each character has, the player has to empty the opponent’s health bar before the enemy empties your health bar. The movement in this game is restricted in the 2d plane that means that the player can move from left to right and on the vertical plane by jumping. While the fight is taking place, both characters will fill a bat situated in the corner called pow (for power). It fill when you get hit, and when it’s full, your attack will deal more damage. This bar does not reset between rounds, and different characters fill it in different ratios.
 The player selects a difficulty, and afterwards chooses the character that he is going to be using for the rest of the fight till he dies or wins. 

The games are played at the best of three consecutive duels, but if one of the players wins the first two duels, the third one is not played and victory is declared. These duels last till one of the characters die or when the 99 second countdown is over.

At the end of each game a score is declared, and the score is decided by three factors:

 -Life: Depending on your remaining life at the end, you get score that is added to the total.

 -Time: Defeating your opponent faster also grants you a better score.

 -Hitting percentage: Your percentage of successful hits adds points to your total score.

All this points are combined, and added to your total score. This score is saved for the rest of the game, and every game you play against different characters adds points to your total.
There is a chance that both characters attack at the same time, in this case, the player has to win de duel by smashing a button as fast and as many times as possible till he wins or loses. Then both players get knocked backed and the weapons are droped on the floor. Both players need to pick them up again. Also deferent characters have attacks that throw their weapon, in this case, they also need to pick the weapon to be able to attack with it. There could also be the case that your weapon brakes, in that case you continue the match with your fists and legs, all characters have a different rate at witch the weapon brakes.

# Characters

### GEN-AN:

He uses a claw that can be extended by the use of a hidden chain, and also spits venomous gas  to defeat his opponents

Attacks: 

-Knee Kick 1200

-Gen-An Deadly Claw 1400

-Crawling 0

-Poison Cloud Puff 1350

-Slaughterhouse Tumble 1400

![](https://vignette.wikia.nocookie.net/snk/images/6/6c/Genanss.gif/revision/latest?cb=20100509121828)

![](https://pbs.twimg.com/media/D3I61rwWsAA73LV.png)

### GALFORD:

He fights along side with his dog Poppy, and uses teleportation tecnics and illusions to confuse the opponent.

Attacks:

-Rolling Drop 1450

-Executioner Slash 950

-Leg Throw 800

-Stardust Drop 600

-Wall Jump 0

-Plasma Blade 950

-Strike Heads 1300

![](https://vignette.wikia.nocookie.net/snk/images/6/6d/Galfordss.gif/revision/latest?cb=20100505122811)

![](https://pbs.twimg.com/media/D3I42e9WkAALsfl.png)

### HAOHMARU:
By using his long katana he can deflect attacks and projectiles form the enemies, and he can also send tornados to deal damage.

Attacks: 

-Side Throw 1350

-Vacuum Overhead Throw 1900

-Cyclone Slash 1650

-Crescent Moon Slash 2250

![](https://pbs.twimg.com/media/D3I40XPWkAAwCEC.png)

![](https://vignette.wikia.nocookie.net/snk/images/d/d5/Haohmaruss.gif/revision/latest?cb=20100429054831)

### UKYO:

Ukyo has a more defensive playstyle, reling on counter attacks to defeat the enemies with his katana.

Attacks: 

-Destroy Slash 950

-Sky Drop Throw Slash 1950

-Fall Reprobacy 1450

-Catch Thow 1300

-Concealed Sabre Snowfall Slash 2000

![](https://vignette.wikia.nocookie.net/snk/images/b/b2/Ukyoss.gif/revision/latest?cb=20100507153833)

![](https://pbs.twimg.com/media/D3I41LtWkAEc8Ob.png)

### CHARLOTTE:

She uses a long range weapon that defines her play style, long range attacks to avoid getting close to the opponents.

Attacks:

-Lance de Lion 1550

-Splash Fount 1200

-Power Gradation 550

![](https://vignette.wikia.nocookie.net/snk/images/3/3b/Charlottess.gif/revision/latest?cb=20100429062227)

![](https://pbs.twimg.com/media/D3I6OOkWkAA61oh.png)

### TAMTAM:

Utilizing his long limbs and sword he has one of the longest attack ranges in the game. He can protect itself by throwing skulls.

Attacks:

-Multa Kaput Inclusio 950

-Multa Gradius Inclusio 850

-Multa Gradius Inclusio 950

-Mula Gaboora 1900

-Paguna Paguna 700

-Ahaooh Gabora 2250

-Pagona Dios 1900

![](https://vignette.wikia.nocookie.net/snk/images/1/1f/Tamtamss.gif/revision/latest?cb=20100509115937)

![](https://pbs.twimg.com/media/D3I77s6X0AE9Nke.png)

### KYOSHIRO:

He fights with a spear and fans. Fighting form a distance and mid-range.

Attacks:

 -Lance Throw Fandango 1250

-Whiling Throw 1450

-Hair Strangle Fandango 1350

-Whiling Throw 850

-Hair Strangle Fandango 700

-Crawling 0

-Lion's Tail Blast 2250

-Twisting Heavens 2050

-Dance of Fire 950

-Cut Wind Fan 1350

-Smoldering Blood Pounce 2250

![](https://vignette.wikia.nocookie.net/snk/images/a/aa/Kyoshiross.gif/revision/latest?cb=20100517225537)

![](https://pbs.twimg.com/media/D3I62XLX0AAR4oL.png)

### HANZO:

Being a ninja, he uses the classical moves such as illusions and teleportation’s and then uses bone-breaking grappling.

Attacks:

-Sky Willing Throw 1200

-Head Throw Slash 1650

-Head Throw 1650

-Rolling Aerial Attack 1150

-Wall Jump 0

-Ninja Windsplitter 800

-Ninja Shrike Dash 950

![](https://vignette.wikia.nocookie.net/snk/images/d/d4/Hanzohattoriss.gif/revision/latest?cb=20100507163710)

![](https://pbs.twimg.com/media/D3I41hOXcAAXsCa.png)

### JUBEI: 

He fights with a katana plus wakizashi set and uses slow but powerfull attacks, with the ability to parry too.

Attacks:

-Shoulder Throw 1000

-Pinwheel Throw 950

-Sabre Trash 2100

-Geyser Thrust 1100

-Tsunami Sabre 450

![](https://vignette.wikia.nocookie.net/snk/images/c/c1/Jubeiyagyuss.gif/revision/latest?cb=20100429053538)

![](https://pbs.twimg.com/media/D3I77ZAX0AAnJUZ.png)

### WAN-FU:

He uses to his massive Chinese sword to deal damage at mid-range, and he can also throw his sword to deal damage at opponents dar away.

Attacks:

-Heavy Slash 1200

-Swordplay Blade 1350

-Crushing Tail Smack 950

-Tail Crusher 1200

-Wall Crusher Toss 1350

-Skull Crusher Slam 1350

-Rolling Spirit Blast 600

-Spirit Blast 2250                 

![](https://vignette.wikia.nocookie.net/snk/images/1/14/Wanfuss.gif/revision/latest?cb=20100509115158)

![](https://pbs.twimg.com/media/D3I78XLXgAEeeud.png)

### NAKORURU: 
Nakoruru fights with a kodachi, and a hawk named Mamahaha. She is very fast and can recover from attacks fairly quickly

Attacks:

-Cut Sky Throw 950

-Whiling Breast Blade 1650

-Deadly Cut Claw 1450

-Triple Kick 1500

-Wall Jump 0

-Annu Mutsube 1650

-Lela Mutsube 1200

-Annube Yatoro 1650


![](https://vignette.wikia.nocookie.net/snk/images/d/d8/Nakoruruss.gif/revision/latest?cb=20100521001230)

![](https://pbs.twimg.com/media/D3I31g-X0AAtXhq.png:large)


### EARTHQUAKE:
The advantage of earthquake over the other characters is his kusarigama reach that can cross the entire map basically. He can spin towards his opponent and his attacks are quite slow.

Attacks:

-Death Throw 1450

-Skunk Burst 2150

-Wall Jump 0

-Fat Chainsaw 1850

-Bounding Fat 1400

![](https://vignette.wikia.nocookie.net/snk/images/0/0c/Earthquakess.gif/revision/latest?cb=20100410092901)

![](https://pbs.twimg.com/media/D3I62HOX4AAnyXX.png)

## Non-Playable Characters:

### Mamahaha: 
One of Nakoruru's animals, it follows her around the match.

![](https://vignette.wikia.nocookie.net/snk/images/5/5d/Nakorurussbird.gif/revision/latest?cb=20100505135810)

### Poppy:
Poppy is Galford's adopted dog, and trained with him since he was small. During the game stays close to Galford.

![](https://vignette.wikia.nocookie.net/snk/images/b/b7/Poppyss.gif/revision/latest?cb=20100505123004)

### Kuroko:
He is the ninja referee of all the games that the player plays.

![](https://vignette.wikia.nocookie.net/snk/images/7/7c/Kurokoss2.gif/revision/latest?cb=20100517175407)

### Shiro Tokisada Amakusa:
He is the final boss of the game, and his intention is to steal all the energy form the warriors and resurrect Ambrosia.

![](https://vignette.wikia.nocookie.net/snk/images/6/67/Amakusass.gif/revision/latest?cb=20100517181222)

# Controls

![](https://www.arcade-museum.com/images/118/1181242157309.jpg)




