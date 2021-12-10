# List of commands
The following commands are used if you write before them "python3 qftools.py". There is always a short command (with only one "-") and a long command (with "--"). Only use one option at a time.
## Version
```console
-v, --version
```
## Help
```console
-h, --help
```
## Wick contractions
```console
-w, --wick <type> <mode> <output> <fields>
```
**type**: *rsf* (for real scalar field), *csf* (for complex scalar field)\
**mode** : *all* (list all possible contractions), *vac* (only vacuum-like contractions), *nvac* (only non-vacuum-like contractions)\
**output** : *print* (print contractions on console), *csv* (save contractions in csv-file), *latex* (generate LaTeX-file)\
**fields** : numbered fields, such that the number symolizes the argument of the field, e.g. 1 2 3 3 (note the spacing)

***

# Examples
## Print-Mode
If you want to calculate <0|T phi(x_1) phi(x_2) phi(x_3) phi(x_3)|0> for a real scalar field phi including all contractions, simply use
```console
python3 qftools.py --wick rsf all print 1 2 3 3
```
The result is printed on the console due to the parameter 'print'. Note that |0> is the free vacuum.\
Output:
```bash
<0|T['1', '2', '3', '3']|0> =

2 x [['1', '3'], ['2', '3']] +
1 x [['1', '2'], ['3', '3']]
process finished in 0.07 ms
```
This should be read as: <0|T hi(x_1) phi(x_2) phi(x_3) phi(x_3)|0> = 2 x <0|T phi(x_1) phi(x_3)><0|T phi(x_2) phi(x_3)|0> + 1 x <0|T phi(x_1) phi(x_2)|0><0|T phi(x_3) phi(x_3)|0>
## CSV-Mode
If you want to calculate <0|T phi(x_1) phi(x_2) phi(x_3) phi(x_3)|0> for a real scalar field phi including all contractions, simply use
```console
python3 qftools.py --wick rsf all csv 1 2 3 3
```
This will create a new csv-file, which, in this case, looks like
```bash
4-point function:,"['1', '2', '3', '3']"
multiplier,contractions to two-point propagators
1,"[['1', '2'], ['3', '3']]"
2,"[['1', '3'], ['2', '3']]"
```
Note, that delimiter="," and that the first column is the combinatorial factor.
## LaTeX-Mode
If you want to calculate <0|T phi(x_1) phi(x_2) phi(x_3) phi(x_3)|0> for a real scalar field phi including all contractions, simply use
```console
python3 qftools.py --wick rsf all latex 1 2 3 3
```
This will create a new tex-file, which, in this case, looks like
```latex
\begin{align}
\langle 0\vert\mathcal{T}\hat{\phi}(x_{1})\hat{\phi}(x_{2})\hat{\phi}(x_{3})\hat{\phi}(x_{3})\vert 0\rangle
&=1\cdot\langle 0\vert\mathcal{T}\hat{\phi}(x_{1})\hat{\phi}(x_{2})\vert 0\rangle\langle 0\vert\mathcal{T}\hat{\phi}(x_{3})\hat{\phi}(x_{3})\vert 0\rangle\\
&=2\cdot\langle 0\vert\mathcal{T}\hat{\phi}(x_{1})\hat{\phi}(x_{3})\vert 0\rangle\langle 0\vert\mathcal{T}\hat{\phi}(x_{2})\hat{\phi}(x_{3})\vert 0\rangle
\end{align}
```