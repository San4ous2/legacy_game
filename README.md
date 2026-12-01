# Legacy: spēles aprāksts

Spele *Legacy* no *Aleksandrs Abbas* ir balstīta uz pazīstamo [Super Mario Bros](https://supermarioplay.com/) un [Doodle Jump](https://doodlejump24.io/) spēļu sajaukšanos. Spēles žanrs ir shooter, platformer. Spelēs laikā būs mērķi kuros ir jātrāpa, tapēc ir jabūt uzmanīgam, lēcot virs heiteriem. Tajā ir saglābati dāžadi elementi no Super Mario Bros piemerām lēgšana uz pretiniekiem, no Doodle Jump ir saglābata kustība uz augšu un kustīgas platformas(*Legacy* gadijumā - heiteri uz platformas), bēt modificēti ir spēlētaja mērķis un visas modeles.

# Speles mērķis, notekumi un spēles cikls

Speles merķis ir lēgt līdzi otrājam vai vairāk CS **Major** trofejam. Punktus igust lēcot pa heitera galvam. Zaudēt var vienīgi kad laiks pargājis 2026 gadu, spēle sākas 2022 gāda. 1 gāds ir 1 minūte tad dotais laiks ir 4 minūtes. Jaunu mēģinajumu var uzsākt pēc pazaudēšanas, uzspiežot pogu ``RESTART``.

1. Start
2. Sākas paiet laiks, pēc primās Major trofejas uzvarās tatad 2022.gāds
3. Broky lēc pa heiterā galvām un dažreiz gaisā nošauj mērķus, iegustot punktus.
4. Kātra gāda beigas ir Major turnīrs, lai to dabūt vajāg piemēroto punktu skaitu.
5. Kād 4 gadi ir pagajuši, tiek izvadīta statistika ar Major trofeju skaitu un tituls vai nu **GOAT**(Ja ir ieguti 3 vai vairāki Major trofeji) vai no **BOT**(Ja ir ieguti mazāk par 3 Major trofeji).

# Vadība

| Darbība | Taustiņš | Rezultāts |
| --- | --- | --- |
| Klikšķināt ar peli | Poga ``RESTART`` | Spēles atkartota sākšana. |
| Uzspīediet | Pogas ``Space``, ``A`` un ``D`` | Lēgt, iet pa kreisi un iet pa labi. |
| Tēmēt un noklīkšķināt peli | Kursors un kreisa pēles poga  | Nošaut vienu lodi. |

# Spēles objekti un mehānikas

| Objekts | Uzdevums | mijedarbība |
| --- | --- | --- |
| Spelētajs | Tīkt līdz vismaz 1 Major trofējam. | Lēc pa heiteru galvam un nošauj mērķus. |
| Heiteri | Palenināt spelētaju un neļaut viņam tikt līdz Major trofējam. | Ja spēlētājs lēc tieši uz galvās tad tie dod boost, ja nē tad pretēji palenīna. |
| Kustošie mērķi | Palielinā punktus spēlētajām. | Kustās un ja spelētais trapīs ar lodi, dos punktus. | 

## Speles mehanikās
1. Šaušāna
2. Lēgšana
3. Temēšana
4. Kustošie mērķi
5. Punktu sistēma

## Sadursme
Kad spēlētajs lēc uz heitera galvu, viņam piešķiras atrumā boost.

# Spēles ekrāna makets

![skice](images/mvp.png)

Attelā ir redzami heiteri sarkanajos kostīmos, mērķi ari ir uzzimēti ar sarkanu krāsu, un centrā ir pāts spelētajs ar Faze Clan marķējumu(sarkanais burts F).

# Iss tehniskais plāns
Spēles izstradāšanai ir izmantōta C++ valoda. Spēlei nepieciešami 3 mainīgie.
1. ``bool`` ``is_onground``, nosaka vai ir japivieno gravītaciju vai ne.
2. ``int`` ``major_ct``, Major trofeju skaits,kas būs paradīts spēles beigās.
3. ``int`` ``year``, gadu skaits, ar ko bus noteikts atlikušais laiks.

## Gravitācijas mehanikas pseidokods
```text
    double gravity = -9.8; 
    if (!is_onground) {
        p.y += gravity;
    }
```

# MVP un darba plāns
## MVP mehanikās
1. Lēgšana
2. Šaušana
3. Temēšana
4. Kustība

## Plāns 
1. Posms

        Būs istenotas kustība un lēgšana.
2. Posms
        
        Būs uzzimēti limeņi, heiteri, mērķi un pats spelētajs, un uzrakstīti skripti. 
3. Posms

        Būs istenota temēšana, punktu sistēma un viss būs galīgi pulēts.

## Idejas pievienošanai
1. Co-op, jo CS ir komandu spēle un viens cilvēks nevar vienīgi ar savu spēku uzvarēt Major trofeju.

2. Vairāku spēletaju karjeras, ne tikai broky. Kur  kātram būs savi gadi un savs ierocis.


# Parbaudes plāns

| Situācija | Spelētaja Darbība | Rezultāts |
| --- | --- | --- |
| Lode trāpija pa mērķi | Izšaut lodi | Palielinājas punktu skaits. |
| Spēlētājs uzlēca uz heitera galvas| - | Spēlētājām palielinājas ātrums. |
| Spēlētājām beidzās laiks | Spēlētājām nepietīka punktus līdz kaut vienām Major trofejam.| Statistikā parādas **BOT**. |

# Avoti
* https://doodlejump.fun/
* https://supermarioplay.com/
* https://fazeclan.com/pages/team
* https://cplusplus.com/doc/tutorial/
