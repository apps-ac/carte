# carte

## Siti permessi
`index.html` ha una Content-Security-Policy: girano solo i suoi script (riconosciuti dall'impronta) e si contattano solo i siti elencati. Dopo ogni modifica agli script dentro `index.html` lanciare `python3 csp.py`, altrimenti l'app resta bianca. I siti permessi sono in `csp.py`.
