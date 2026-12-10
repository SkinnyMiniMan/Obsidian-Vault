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

