Zachovavaji tvar i objem
Vetsi hustota $\rightarrow$ tepelna vodivost, pevnost, vedeni mechanickych

vlastnosti:
	bod tani
		krystalicke (sul, drahe kovy)
			krystalova mrizka
			pevne, krehke
		amorfni (vosk, zelezo)
			nahodne
			tvarne
	el. vodivost
	magnetismus

```tikz
\usepackage{pgfplots}

\begin{document}

\begin{tikzpicture}
\begin{axis}[
xmin=0,
xmax=10,
ymin=0,
ymax=10,
axis lines=middle,
axis line style={line width=1.2pt},
grid=major,
grid style={line width=0.3pt},
xtick distance=1,
ytick distance=1,
every axis plot/.append style={draw=white, line width=1.5pt},
]

\addplot coordinates {(0,0) (1,2)};
\addplot coordinates {(1,2) (4,2)};
\addplot coordinates {(4,2) (7,8)};

\end{axis}
\end{tikzpicture}

\end{document}
```
vlastnosti krystalickych
	monokrystal
		krystalova mriz v celem objemu
	polykrystal
		vic mrizek v jednom krystalu

izotropie
	nezalezi na smeru

anizotropie
	zalezi na smeru

krystalova mriz
	zakladni bunka (nejmensi element)
	opakovavani v pnostoru cele mriz
	krystalove osy popisuji smer
	kostky
		![[Pasted image 20261020092352.png]]
		prosta (1)
			$n=1$
		prostorove centrovana (2)
			$n=2$ 
		plosne centrovana (3)
			$n=4$ 


poruchy krystalove mrizky
	intertielarni atom
		![[Struktura a vlastnosti pevnych latek 2026-10-20 09.32.27.excalidraw]]
		vakance - atom chybi
	primes
		![[Struktura a vlastnosti pevnych latek 2026-10-20 09.34.48.excalidraw]]
		jiny atom misto puvodniho
		zmena vlastnosti (polovodice, ocel, bronz)
	dislokace
		hranova
		sroubova

mrizkovy parametr
	a - delka strany
	$$\rho=\frac{m}{v}=\frac{{n\cdot AR\cdot m_{u}}}{a^{3}}$$ 
$n= \ 2$
$a= \ ? \ [mm]$ 
$Ar=55,85$ 
$\rho=7870 \frac{kg}{m^{3}}$
$m_{u}=1,66\cdot 10^{-27}kg$

$$a^{3}=\sqrt[3]{ \frac{{n\cdot Ar\cdot m_{u}}}{\rho} }$$ $$\sqrt[3]{ \frac{{2\cdot 55,85\cdot 1,66\cdot 10^{-27}}}{7870} }=2,87\cdot 10^{-10}$$
### Deformace telesa
pusobeni sily
pusobeni teploty
pruzna deformace (elasticka)
	teleso se vraci do puvodniho stavu
plasticka deformace (tvarna)
	teleso se nevraci do puvodniho stavu
deformace tlakem
deformace tahem