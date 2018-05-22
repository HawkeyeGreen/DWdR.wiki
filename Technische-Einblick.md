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

Dadurch können Effekte besonders leicht eingestellt werden, ob sie durch bestimmte andere Effekte betroffen werden,
oder nicht. Ein TotalAdditiv wird nie von einem Multiplikator betroffen werden, während ein BasicAdditiv von allen Multiplikatoren betroffen wird.

## Was bedeutet das für mich?
Mit diesen Informationen könnt ihr euch erklären, was es bedeutet, wenn an einem Effekt im Spiel zum Beispiel folgendes angegeben ist:

Effekt: Bonus auf Produktion
+2 BasicAdditiv

Und auf einem anderen Effekt folgendes:
Effekt: Bonus auf Produktion
+4 TotalAdditiv

Denn während der TotalAdditiv immer gleich sein wird (völlig egal welche Faktoren durch andere Effekte entstehen), werden die Additiven Effekte der inneren Schichten stets durch die Multiplikatoren beeinflusst. Ob das gut oder schlecht ist, werdet ihr selbst entscheiden müssen ;)

# Generierung und Verwaltung des Hyperlane-Netzwerkes
Das Hyperlane-Netzwerk stellt all jene Pfade in eurem Universum dar, die von Schiffen mit Hyperlane-Antrieb beflogen werden können. Erstellt wird das Netzwerk, nachdem die Galaxie erstellt wurde.

Die verschiedenen Ebenen des Netzwerkes werden durch Graphen repräsentiert. Bis auf die Schattenwege ("Shadow Lanes") sind alle Graphen ungerichtet.