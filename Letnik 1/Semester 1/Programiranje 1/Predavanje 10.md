<div> 
	<div style="float: left;">
		<a class="internal-link" href="predavanje 9">◀ Prejšnje predavanje</a>
	</div> 
	<div style="float: right;"> 
		<a class="internal-link" href="predavanje 11">Naslednje predavanje ▶</a> 
	</div> 
	<div style="clear: both;"></div>
</div>

"Ana je bila slab programer in goljuf, ampak je bila zvita"
```python
def sodi_lihi(S):#Anina funkcija
	if s == []
		return True
	prvi = s[0]
	ostanek = s[1:]
	if prvi % 2 == 1:
		return False
	else:
		return lihi_sodi(ostanek)

def lihi_sodi(s):#Bertina funkcija
	if s == []
		return True
	prvi = s[0]
	ostanek = s[1:]
	if prvi % 2 == 0:
		return False
	else:
		return sodi_lihi(ostanek)
```
REKURZIJA!!!
```python
def sami_sodi(s):
	if s = []
		return True
	prvi = s[0]
	ostanek = s[1:]
	if s % 2 == 1:
		return False
	return sami_sodi(ostanek)
```

Boljše verzije prejšnjih funkcij
```python
def sodi_lihi(s):
	return s == [] or s[0] % 2 == 0 and lihi_sodi(s[1:])

def lihi_sodi(s):
	return s == [] or s[0] % 2 == 1 and sodi_lihi(s[1:])

#Rekurzivno
def sami_sodi(s):
	if s == [] or s[0] % 2 == 0 and sami_sodi(s[1:])

#Funkcijsko
def sami_sodi(s):
	return all(x % 2 == 0 for x in s)

#Postopkovno
def sami_sodi(s):
	for x in s:
		if x % 2 == 1:
			return False
	return True
```


```python
def prvo_sodo(s):
	if s == []:
		return None
	if s[0] % 2 == 0:
		return s[0]
	return prvo_sodo(s[1:])
```

```python
def zadnji_štajerc(s):  
    if s == []:  
        return None  
    zšvos = zadnji_štajerc(s[1:])  
    if zšvos != None:  
        return zšvos  
    if s[0] % 2 == 0:  
        return s[0]  
    return None
    
  
def vsota(s):  
    if s == []:  
        return 0  
    return s[0] + vsota(s[1:])
```

```run-python
def stevilo_razporedov(n):#Fibonaci ball
	if n == 1:
		return 2
	if n == 0:
		return 1
	return stevilo_razporedov(n-1) + stevilo_razporedov(n-2)

print(stevilo_razporedov(15))
```

Imena v rodbini (jaz sem Barbara):
```python
def imena(oseba):
	s = [oseba]
	for otrok in rodbina[osebe]:
		s += imena(otrok)
	return s
```
ni dobro imeti globalne spremenljivke v katero boš shranjeval, ker jo boš moral vsakič brisat, drugače bodo napake.
še en način:
```python
def imena2(oseba, s)
	s.append(oseba)
	for otrok in rodbina[oseba]:
		imena2(otrok, s)

obiskovalci = []
imena2("Elizabeta", obiskovalci)
print(obiskovalci)
```