<div> 
	<div style="float: left;">
		<a class="internal-link" href="predavanje 7">◀ Prejšnje predavanje</a>
	</div> 
	<div style="float: right;"> 
		<a class="internal-link" href="predavanje 9">Naslednje predavanje ▶</a> 
	</div> 
	<div style="clear: both;"></div>
</div>

`t is u`
vrne True če (t in u) kažeta na isto stvar
če sta, potem kar naredim z t se naredi tudi z u (ker kažeta na isto stvar)

= v pythonu samo "riše puščice", ničesar ne kopira

`t = []`
naredi to: ustvari prazen seznam, nato pa t poveže z tem praznim seznamom

```run-python
e = []
s =[e, e, e, [], e]

s[0].append(5)
print(s)

e.append(7)
print(s)

print("\n"+"Meti:")

meti = [[]]*6
print(meti)
meti[0].append(1)
print(meti)
print(meti[0] is meti[1])
```



```run-python
a = "Ana"
b = "Ana"
print(a is b)#to dela ker nizov ne more spreminjat

a = "Ana"
b = "An"
b = b + "a"
print(a is b)

a = "Ana"
b = "An"
b += "a" #včasih naredi goljufijo tukaj in spremeni niz, ampak le če ga noben ne gleda
print(a is b)
```

`is` ni isto kot `==`
delaj pa to `x is None`

```run-python
def f(s, x):
	s.append(1)
	x = 5

p = [4, 5, 6]
t = 10

f(p, t)
print(p)
print(t)
```
funkcija p in t poveže na s in x, p-ju (tudi s-ju) appenda 1, t-ju pa ne stori nič, x-u priredi vrednost iz 10 na 5

aka. funkciji se prenašajo objekti
FUNKCIJA NE SME SPREMINJAT VREDNOSTI SVOJIH ARGUMENTOV!!
RAZEN ČE JE TO NJEN NAMEN!!!

funkcija najprej preveri lokalne spremenljivke, nato globalne (shadowing, ker zasenči globalni x)

`s = s.copy()`, tako ne moreš pokvarit s-ja

"V vzgojenih jezikih so funkcije prvo razredni elementi"
```python
def f(t, s):
	return t(s)
	
def t(x):
	return min(x)
```
funkcije lahko sprejemajo in vrnejo karkoli, tudi tip (`int`, `float`), modul (`math`)...
aka. funkcija kot argument dobi objekt, ne dobi kopije objekta, pointerja na objekt...
to je pa zato ker večine stvari ne moreš kopirat (moduli, tipi...)
