Fazovy diagram (p-T)

```tikz
\usepackage{pgfplots}
\begin{document}
\begin{tikzpicture}
\begin{axis}[
width=14cm,
height=10cm,
xlabel={$T$},
ylabel={$p$},
label style={font=\Large},
xmin=0, xmax=10,
ymin=0, ymax=10,
axis lines=left,
xtick=\empty,
ytick=\empty,
clip=false,
every node/.style={font=\Large},
]
% sublimacni krivka (pevna latka - plyn)
\addplot[domain=0.3:2.5, samples=120, thick] ({x},{0.231*x^1.6});
% krivka tani (pevna latka - kapalina)
\addplot[domain=0:4.6, samples=60, thick] ({2.5+0.09*x},{1.0+1.8*x});
% krivka vypařovani (kapalina - plyn)
\addplot[domain=2.5:8, samples=120, thick] ({x},{1+0.35*(x-2.5)+0.042*(x-2.5)^2});
% trojny bod
\addplot[only marks, mark=*, mark size=2.6pt] coordinates {(2.5,1.0)};
\node[below right] at (axis cs:2.5,1.0) {trojny bod $T$};
% kriticky bod
\addplot[only marks, mark=*, mark size=2.6pt] coordinates {(8,4.2)};
\node[above right] at (axis cs:8,4.2) {kriticky bod $K$};
% popisky krivek (vodorovne)
\node at (axis cs:1.6,1.45) {sublimace};
\node at (axis cs:3.6,7.6) {tani};
\node at (axis cs:5.2,1) {vypařovani};
% oblasti
\node at (axis cs:1.3,4.6) {pevna latka};
\node at (axis cs:5.5,6.6) {kapalina};
\node at (axis cs:6.6,1.2) {plyn};
\node[align=center] at (axis cs:9.0,7.6) {nadkriticka\\tekutina};
\end{axis}
\end{tikzpicture}
\end{document}
```
