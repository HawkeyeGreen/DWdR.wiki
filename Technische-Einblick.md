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

### Was bedeutet das für mich?
Mit diesen Informationen könnt ihr euch erklären, was es bedeutet, wenn an einem Effekt im Spiel zum Beispiel folgendes angegeben ist:

Effekt: Bonus auf Produktion
+2 BasicAdditiv

Und auf einem anderen Effekt folgendes:
Effekt: Bonus auf Produktion
+4 TotalAdditiv

Denn während der TotalAdditiv immer gleich sein wird (völlig egal welche Faktoren durch andere Effekte entstehen), werden die Additiven Effekte der inneren Schichten stets durch die Multiplikatoren beeinflusst. Ob das gut oder schlecht ist, werdet ihr selbst entscheiden müssen ;)

# Generierung und Verwaltung des Hyperlane-Netzwerkes, der Astralpfade und der karmal-verknüpften Systeme
Es gibt eine Reihe von Antrieben, die nur auf festen Pfaden von System zu System reisen können. Um diese Pfade effektiv technisch repräsentieren zu können, verwendet das SL-Tool Graphen. [(Was Wikipedia dazu sagt)](https://de.wikipedia.org/wiki/Graph_(Graphentheorie))

In den Graphen sind die Systeme Knoten und die Wege Kanten. Dabei verwenden alle Netzwerke eigene Graphen (das erleichtert die Implementierung, da dann jeder Antrieb zur Wegfindung seinen eigenen Graphen verwenden kann).

Die Wegfindung erfolgt anhand des Dijkstra-Algorithmus [(Was Wikipedia dazu sagt)](https://de.wikipedia.org/wiki/Dijkstra-Algorithmus), was euch stets den kürzesten Weg zum Ziel garantieren sollte, wobei der Algorithmus etwas optimiert wird anhand der Meta-Informationen, die die wir durch die Repräsentation von Systeme, Systemshaufen o.ä. während der Generierung erstellt haben.

Die Erstellung der Netzwerke folgt für jedes Netzwerk etwas anderen Regeln.
## Generierung des Hyperlane-Netzwerkes
Das Hyperlane-Netzwerk weist 5 Abstufungen auf. Es gibt die natürlichen Hyperraumpfade, die Tier-1-, Tier-2- und Tier-3-Hyperlanes und es gibt die Schattenpfade ("Shadow Lanes"). In dieser Reihenfolge werden auch die Graphen erzeugt, wobei die jeweils höheren Graphen stets aus den vorhergegangenen abgeleitet werden.
Die natürlichen Pfade werden erzeugt, sobald alle Systeme in der Galaxie generiert wurden. Von einem zufälligen Startsystem aus wird ein Crawler mit einer zufälligen Tiefe auf die umgebenden Systeme losgelassen und fügt sie zu einer Zusammenhangskomponente des Graphen zusammen.(<- Dieser Prozess wird btw an verschiedensten Stellen der Galaixe durchgeführt) Von diesen Einzelteilen gehen die Crawler für das Tier-1-Netzwerk aus und davon wiederum die des Tier-2...
Verändert sich beispielsweise eine Lane der Tier-2-Ebene ändert sie sich entsprechend auch im Graphen der Tier-3-Ebene und der Shadow Lane-Ebene.
Das ausführlichste Netzwerk ist dabei die Tier-1-Ebene, welche mit den Startantrieben der Hyperlane-Klasse bereits nutzbar ist.
## Generierung der Astralpfade
Die Astralpfade werden überall in der Galaxie von Systemen mit hoher magischer Stärke zu Systemen mit niedrigerer magischer Stärke gepflochten. Ähnlich wie bei den Hyperlanes gibt es hier eine Pfadstärke, die anzeigt, welche Antriebe ein Schiff braucht, um den Pfad zu nutzen. Umso geringer die Pfadstärke umso besser muss der Antrieb sein
## Verknüpfung der karmal-ähnlichen Systeme
Die Erstellung des Karmalnetzwerkes erfolgt anhand der göttlichen Aspekte, die in einem System ausgeprägt sind. All jene Systeme, die sich ähnlich sind, werden miteinander verknüpft. Die Stärke der Verknüpfung hängt davon ab, wie stark die Karmalität in den Systemen ist. Diese Stärke entscheidet wieder, ob ein Schiff mit seinem Antrieb eine Verknüpfung nutzen kann.
##  So ähnlich: Massenportalnetzwerk
Die Massenportale sind ebenfalls in einem Graphen repräsentiert. Hierbei ist es so, dass alle primären (1-zu-1) Portale nur eine Kante aufweisen (zu ihrem Partner Portal), während alle Sekundären mit allen anderen Sekundären ihres Peer-Netzwerkes verknüpft werden. So kann auch hier eine Route via Graphen gebildet werden.