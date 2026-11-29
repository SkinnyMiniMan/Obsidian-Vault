<span style="font-weight:bold; text-decoration:underline">IEEE 754:</span>
- število v plavajoči vejici lahko zapišemo z 32, 64 ali 128 biti
	- 32 bitov - <span style="background-color:rgba(64, 192, 87, 0.35)">enojna natančnost</span> -> z tem se bomo ukvarjali
	- 64 bitov - dvojna natančnost
	- 128 bitov - četvorna natančnost
	še en detajl
		1001 -> 1001 * 2<sup>0</sup> = 100,1 * 2<sup>1</sup> = 10,01 * 2<sup>2</sup> = 1,001 * 2<sup>3</sup>.....
		v vseh primerih moramo vedeti kje je vejica -> zato se dogovorimo
		1. Pred vejico je vedno samo en bit
		2. ta bit mora biti 1
		1110 -> 1,110 * 2<sup>3</sup>
		0010 -> 1,0 * 2<sup>1</sup>
		0,01101 -> 1,101 * 2<sup>-2</sup>
		vsako število se začne z "1," zato mi tega ni treba pisat -> ni mi treba zapisati cele velikosti le vse bite za vejico -> MANTISA
	32 bitov IEEE 754 zapis: <span style="color:#9c36b5">NORMALIZIRANA ŠTEVILA</span>
	![[32  - bitni zapis float]]
	Velikost = (-1)<sup>P</sup> * 1, m * 2<sup>E-127</sup>
	x = 0 | 10110100 | 1110.....0
	  P         E               m
	Vrednost(x) = 2<sup>0</sup> * 1,1110...0 * 2
		E: 10110100
		128 + (32 + 16 + 4) = 128 + 62 = 180
		= +1 * 1,111 * 2<sup>53</sup>
		= +(2<sup>53</sup> + 2<sup>52</sup> + 2<sup>51</sup> + 2<sup>50</sup>)

Ali je res možno vsa števila zapisati vsa števila tako, da je vedno "1," spredaj?
poskusimo na majhnih številih, kjer za eksponent uporabimo 3 bite
0,00001 = 0,00001 * 2<sup>0</sup>
	= 0,0001* 2<sup>-1</sup>
	= 0,001* 2<sup>-2</sup>
	= 0,01* 2<sup>-3</sup>
	= 0,1* 2<sup>-4</sup>
	= 1,0 * 2<sup>-5</sup>
000 = -3 .... 111 = 4 (zapis z odmikom)
najmanjši eksponent je -3!!!, ne moremo zapisati -5!!!!
0,01 * 2<sup>-3</sup> -> to je največ kar lahko premaknem vejico
Zmenimo se: če so v eksponentu same 0, potem nimamo števil, ki se začnejo z "1,", se začnejo z "0," -> ta števila se imenujejo <span style="color:#9c36b5">DENORMALIZIRANA</span>