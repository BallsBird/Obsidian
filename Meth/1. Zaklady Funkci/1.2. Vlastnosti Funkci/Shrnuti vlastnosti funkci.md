**Linearni funkce** $$f\cdot y=ax+b$$
$a>0$

```tikz
\usepackage{pgfplots}

\begin{document}

\begin{tikzpicture}
\begin{axis}[
xmin=-3,
xmax=3,
ymin=-3,
ymax=3,
axis lines=middle,
axis line style={line width=1.2pt},
grid=major,
grid style={line width=0.3pt},
xtick distance=1,
ytick distance=1,
every axis plot/.append style={draw=white, line width=1.5pt},
]

\addplot coordinates {(-2,-2) (2,2)};

\end{axis}
\end{tikzpicture}

\end{document}
```
$\mathfrak{D}_f=\mathbb{R}$
$\mathfrak{H}_{f}=\mathbb{R}$
rostouci, prosta
ani shora, ani zdola omezena

$a<0$
```tikz
\usepackage{pgfplots}

\begin{document}

\begin{tikzpicture}
\begin{axis}[
xmin=-3,
xmax=3,
ymin=-3,
ymax=3,
axis lines=middle,
axis line style={line width=1.2pt},
grid=major,
grid style={line width=0.3pt},
xtick distance=1,
ytick distance=1,
every axis plot/.append style={draw=white, line width=1.5pt},
]

\addplot coordinates {(-2,2) (2,-2)};

\end{axis}
\end{tikzpicture}

\end{document}
```
$\mathfrak{D}_f=\mathbb{R}$
$\mathfrak{H}_{f}=\mathbb{R}$
klesajici, prosta
ani shora, ani zdola omezena


$a=0$
```tikz
\usepackage{pgfplots}

\begin{document}

\begin{tikzpicture}
\begin{axis}[
xmin=-3,
xmax=3,
ymin=-3,
ymax=3,
axis lines=middle,
axis line style={line width=1.2pt},
grid=major,
grid style={line width=0.3pt},
xtick distance=1,
ytick distance=1,
every axis plot/.append style={draw=white, line width=1.5pt},
]

\addplot coordinates {(-2,2) (2,2)};

\end{axis}
\end{tikzpicture}

\end{document}
```
$\mathfrak{D}_f=\mathbb{R}$
$\mathfrak{H}_{f}= \text{b}$
konstantni (neni prosta)
vzdy suda, licha pokud $b=0$
v kazdem bode omezena

**Absolutni hodnota** $$f\cdot y=a|x-b|+c$$
$a>0$
```tikz
\usepackage{pgfplots}

\begin{document}

\begin{tikzpicture}
\begin{axis}[
xmin=-3,
xmax=3,
ymin=-3,
ymax=3,
axis lines=middle,
axis line style={line width=1.2pt},
grid=major,
grid style={line width=0.3pt},
xtick distance=1,
ytick distance=1,
every axis plot/.append style={draw=white, line width=1.5pt},
]

\addplot coordinates {(-3,3) (0,0)};
\addplot coordinates {(0,0) (3,3)};

\end{axis}
\end{tikzpicture}

\end{document}
```
$\mathfrak{H}_{f}=<c;+\infty)$
neni prosta
klesajici do bodu c
zdola omezena
minimum v bode c

$a<0$
```tikz
\usepackage{pgfplots}

\begin{document}

\begin{tikzpicture}
\begin{axis}[
xmin=-3,
xmax=3,
ymin=-3,
ymax=3,
axis lines=middle,
axis line style={line width=1.2pt},
grid=major,
grid style={line width=0.3pt},
xtick distance=1,
ytick distance=1,
every axis plot/.append style={draw=white, line width=1.5pt},
]

\addplot coordinates {(-3,-3) (0,0)};
\addplot coordinates {(0,0) (3,-3)};

\end{axis}
\end{tikzpicture}

\end{document}
```


$\mathfrak{H}_{f}=(-\infty;c>$
neni prosta
rostouci do bodu c
shora omezena
maximum v bode c