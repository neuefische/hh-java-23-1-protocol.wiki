# Exceptions

```
Hozan
```

# Collections

- Collections sind Objekte, die eine Gruppe von Elementen speichern und manipulieren können
- Im Gegensatz zu [Arrays](https://github.com/neuefische/hh-java-23-1-protocol/wiki/1-Programmierung--%23-1-Java#array) mehr Operationen und Flexibilität (z.B. Einfügen, Löschen, Sortieren, etc.)

## ArrayList
<pre>
ArrayList<<i>DATENTYP</i>> <i>VARIABLE</i> = new ArrayList<<i>DATENTYP</i>>();
</pre>


Beispiel:

`ArrayList<String> liste = new ArrayList<String>();`


### Wichtige Methoden
| Funktion | Methode | Beispiel | 
| ------------- | ------------- | ------------- |
| Element hinzufügen | `add(INDEX, "VALUE")` | `liste.add(2, "Johann")` |
| Element überschreiben | `set(INDEX, "VALUE")` |`liste.set(2, "Johannes")` |
| Element ausgeben | `get(INDEX)` | `liste.get(2)` |
| Element entfernen | `remove(INDEX)` | `liste.remove(2)` |
| Anzahl der Elemente | `size()` | `liste.size()` |
| Entfernt alle Elemente | `remove()` | `liste.remove()` |

Beispiel für verkürzte Möglichkeit um ArrayList zu erstellen & Elemente hinzuzufügen:

`ArrayList<String> liste = new ArrayList<String>(Arrays.asList("Element 1", "Element 2", "Element 3"));`

## HashMap
- **Key** anstatt Index
- Key ist eindeutig
- Keys können verschiedene Datentypen (String, Integer, etc.) haben
<pre>
HashMap<<i>KEYDATENTYP</i>, <i>VALUEDATENTYP</i>> <i>VARIABLE</i> = new HashMap<>();
</pre>

Beispiel:

`HashMap<Integer, String> liste = new HashMap<>();`

### Wichtige Methoden 
| Funktion | Methode | Beispiel | 
| ------------- | ------------- | ------------- |
| Element hinzufügen | `put(KEY, "VALUE")` |`liste.put(5, "Johann")` |
| Element überschreiben | `put(KEY, "NEW VALUE")` | `liste.put(5, "Johannes")` |
| Element ausgeben | `get(KEY)` | `liste.get(5)` |
| Element entfernen | `remove(KEY)` | `liste.remove(5)` |
| Anzahl der Elemente | `size()` | `liste.size()` |
| Entfernt alle Elemente | `clear()` | `liste.clear()` |

## HashSet
- Erlaubt **keine** doppelten Elemente
- Elemente werden **nicht in bestimmter Reihenfolge** gespeichert
- Haben _keinen Index/Key_ whatever

<pre>
Set<<i>DATENTYP</i>> <i>VARIABLE</i> = new HashSet<>();
</pre>

Beispiel:

`Set<String> liste = new HashSet<>();`

### Wichtige Methoden 
| Funktion | Methode | Beispiel | 
| ------------- | ------------- | ------------- |
| Element hinzufügen | `add("VALUE")` |`liste.add("Johann")` |
| Element entfernen | `remove("VALUE")` | `liste.remove("Johann")` |
| Prüfen ob Element vorhanden | `contains("VALUE")` | `liste.contains("Johann")` |
| Anzahl der Elemente | `size()` | `liste.size()` |
| Entfernt alle Elemente | `clear()` | `liste.clear()` |

## List vs. Map vs. Set
| | ArrayList | HashMap | HashSet | 
| ------------- | ------------- | ------------- | ------------- |
| Sortiert | ✅ | ❌ | ❌ | 
| Duplikate | ✅ | Key: ❌ Value: ✅ | ❌ | 
| Zugriff | Index | Key | - |
| Iterierbar | ✅ | ❌ | ✅ |  