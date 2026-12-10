<div> 
	<div style="float: left;">
		<a class="internal-link" href="predavanje 8">◀ Prejšnje predavanje</a>
	</div> 
	<div style="float: right;"> 
		<a class="internal-link" href="predavanje 10">Naslednje predavanje ▶</a> 
	</div> 
	<div style="clear: both;"></div>
</div>

```python
t = open("planeti.txt")
for vrstica in t
	print(vrstica)
```

To je generator, ko se enkrat vrstica prebere je ne moremo spet prebrati (razen če ponovno odpremo file)
`t.readline()` -> prebere eno linijo (in si zapomne katero, da bo naslednjic naslednjo)
`t.readlines()` -> vrne vse linije kot tabelo nizov (en niz, ena linija)
`t.read()` -> vrne cel tekst kot en niz

če najprej uporabiš readline() bo vrgel to vrstico stran, nato lahko uporabimo readlines() in dobimo vse razn prve vrstice

`planeti = [vrstice.strip().upper() for vrstica in open("planeti.txt)][2:]`

`os.getcwd()` -> dobimo trenutni direktorij
če datoteke ni v trenutnem direktoriju mu moramo dat pot (celo pot ali pot iz direktorija do datoteke; absolutna/relativna pot)
absolutna: začne se z /
relativna so brez
.. -> pojdi en direktorij gor
../.. -> pojdi 2 direktorija gor
skoraj vedno uporabi relativno pot

na windowsing moras vcasih:
`open("planeti.txt", enocoding="utf-8")`

če hočem pisat file:
`f = open("porocilo.txt, "w", encoding=="cp1250")`
`f.write("Jože je pojedel vse čevapčiče, požeruh!")`
`f.close()`
`f.open("porocilo.txt").read()` -> če tukaj ne napišem encodinga lahko pride do frke

```python
ord("a") #97
chr(97) #a
chr(7) #to je pisk for some reason
chr(10) #line feed, nova vrsta
chr(13) #carrige retain, pišeeno čez drugo
chr(8) #del
```
.write zahteva nize, stvari ne pišejo sproti, ampak kadar zapremo, če "škatlica" z nezaprto datoteko izgubi vse "relacije", potem se datoteka zapre (in zapiše stvari ki še niso zapisane)
če odpremo ponovno datoteko z .open("porocilo.txt, "w") potem pobriše kar je v poročilu

```run-python
f = 20
c = (f - 32) * 5 / 9
print(f"{f} Farenheitov je {c} Celzijev")
```
dvojni narekovanji ("" tekst "") naredijo večlinijski niz

```run-python
f = 20
c = (f - 32) * 5 / 9
print(f"{f:10} Farenheitov je {c:25} Celzijev")
```
f izpiše na 10 mest, c pa na 25 mest

```run-python
f = 20
c = (f - 32) * 5 / 9
print(f"{f} Farenheitov je {c:.2f} Celzijev")
```
obstajajo formati: f, g, x(šestnajstiško), o(osmiško), b(dvojiško)....
ponavadi tekst poravna na levo, številke na desno, lahko dodaš < ali > da poravna tekst drugam
pred < ali > znak lahko daš nek znak ki ti ga bo dalo odspredaj

```run-python
f = 20
c = (f - 32) * 5 / 9
print(f"{f:.<10} Farenheitov je {c:6.2f} Celzijev")
```
namesto da jih prinatm jih lahko pišem v datoteko
{kaj izpišem : kako izpišem}
to je string formating (lahko pogoogleaš)