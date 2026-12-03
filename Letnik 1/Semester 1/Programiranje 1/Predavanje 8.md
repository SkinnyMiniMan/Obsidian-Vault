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
