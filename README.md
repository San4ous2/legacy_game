# Broky: spēles aprāksts

Spele Broky no Aleksandrs Abbas ir balstīta uz pazīstamo [Super Mario Bros](https://supermarioplay.com/). Spēles žanrs ir platformer.Spelēs laikā būs daudz dažādi apstakļi tapēc ir jabūt uzmanīgam, lēcot virs heiteriem un citiem pretiniekiem. Tajā ir saglabati dāžadi elementi no super mario piemerām lēgšana uz platformam, bēt modificēti ir spēlētaja mērķis un visas modeles.

# Speles mērķis, notekumi un spēles cikls

Speles merķis ir lēgt līdzi otrājam vai vairāk CS Major trofejam. Punktus igust lēcot pa heitera galvam. Zaudēt var vienīgi kad laiks pargājis 2026 gadu, kamēr spēle sākas 2022 gāda. 1 gāds ir 1 minūte tad dotais laiks ir 4 minūtes.
Jaunu mēģinajumu var uzsākt pēc pazaudēšanas, usspiežot pogu restart.

1. Start
2. Sākas paiet laiks, pēc primās Major trofejas uzvarās tatad 2022.gāds
3. Broky lēc pa heiterā galvām un dažreiz gaisā nošauj mērķus, iegustot punktus.
4. Kātra gāda beigas ir Major, lai to dabūt vajāg piemēroto punktu skaitu.
5. Kād 4 gadi ir pagajuši, tiek izvadīta statistika ar major trofeju skaitu un tituls vai nu GOAT vai no BOT. 

# Vadība

| Darbība | Taustiņš | Rezultāts |
| --- | --- | --- |
| Klikšķināt ar peli | Poga RESTART | spēles atkartota sākšana |
| uzspīediet | pogas Space, A un D | lēgt, iet pa kreisi un iet pa labi |
| tēmēt | kursors | nošaut vienu lodi |

# Spēles objekti un mehānikas

| Objekts | Uzdevums | mijedarbība |
| --- | --- | --- |
| Spelētajs | Tīkt līdz vismaz 1 Major trofējam | lēc pa heiteru galvam un nošauj mērķus |
| Heiteri | Palenināt spelētaju un neļaut viņam tikt līdz major trofējam | Ja spēlētājs lēc tieši uz galvās tad tie dod boost, ja nē tad pretēji palenīna |
| Kustošie mērķi | Dod punktus spēlētajām | Kustās un ja spelētais trapīs ar lodi, dos punktus | 

## Speles mehanikās
1. Šaušāna
2. Lēgšana
3. Temēšana
4. Kustošie mērķi
5. Punktu sistēma

## Sadursme
Kad spēlētajs lēc uz heitera galvu, viņam piešķiras atrumā boost

# Spēles ekrāna makets

![skice](mvp.png)
Attelā ir redzami heiteri sarkanajos kostimos, mērķi ari ir uzzimēti ar sarkanu krāsu, un centrā ir pāts spelētajs ar Faze Clan marķejumu.

# Iss tehniskais plāns
Spēles izstradāšanai ir izmantōta C++ valoda. Spēlei nepieciešami 3 mainīgie
1. is_onground bool, nosaka vai ir japivieno gravītaciju vai ne
2. major_ct int, major trofeju skaits,kas būs paradīts spēles beigās
3. year int , gadu skaits, ar ko bus noteikts atlikušais laiks

## Gravitācijas mehanikas pseidokods
```text
    double gravity = -9.8; 
    if (!is_onground) {
        p.y += gravity;
    }
```

# MVP un darba plāns
1. Lēgšāna
2. Šaušana
3. Temēšana
4. Kustība


#