# Effektsystem
## Wie kommt der 'Echte' Werte heraus?
Jeder Wert im Rundenspiel, auf den Effekte einen Einfluss haben können, wird vor seiner Nutzung wie folgt berechnet:

`((((value + add_1) * mult_1) + add_2) * mult_2) + add_3`

Direkt aus den Kommentaren im Code kommt diese freundliche Liste ^-^

Liste der Modify-Typen
 1. Additiv I -            'Basic Additiv' -           :add_1
 2. Multiplikativ I -      'Inner Multiplikator' -     :mult_1
 3. Additiv II -           'Strong Additiv' -         :add_2
 4. Multiplikativ II -     'Strong Mulitplikator' -    :mult_2
 5. Additiv III -          'TotalAdditiv' -           :add_3