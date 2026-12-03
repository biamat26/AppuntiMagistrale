# Appunti Magistrale – Luiggi

Appunti di Luiggi per la magistrale in Cybersecurity (Sapienza), in LaTeX. Gli appunti di Matteo sono sul branch `main`.

| Materia | Cartella |
|---|---|
| Crittografia (Prof. Venturi) | [`crittografia/`](crittografia/) |
| Distributed Systems | [`sistemi-distribuiti/`](sistemi-distribuiti/) |
| Network Infrastructures (Prof. Cuomo) | [`network-infrastructures/`](network-infrastructures/) |

Preambolo comune (pacchetti, riquadri, macro): [`common/preamble.sty`](common/preamble.sty).

## Compilare

```bash
cd crittografia
latexmk -pdf main.tex
```

Su Overleaf (piano gratuito, limite di 10 secondi) gli appunti interi di Crittografia vanno in timeout. Per questo ci sono anche tre file che compilano una parte alla volta: `parte-1.tex` (Lezioni 1–5), `parte-2.tex` (Lezioni 6–8) e `parte-3.tex` (Lezioni 9 in poi). Su Overleaf si sceglie quale compilare da Menu → Main document.

## Aggiungere una lezione

1. Crea `chapters/lezione-16.tex` che inizia con `\chapter{Lezione 16 – Titolo}`.
2. Aggiungi `\input{chapters/lezione-16}` in `main.tex` e nel file `parte-N.tex` dell'ultima parte.

## Riquadri

- `\begin{inbreve} ... \end{inbreve}`: la definizione corta prima di ogni concetto importante.
- `\begin{esempio} ... \end{esempio}` e `\begin{nota} ... \end{nota}`.
- `\begin{approfondimento}{Titolo} ... \end{approfondimento}`: dimostrazioni, soluzioni, domande di ripasso.

Restano disponibili anche quelli numerati del preambolo (`frameddefn`, `framedthm`, …).
