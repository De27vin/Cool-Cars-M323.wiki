## Filter Popup

## Search Bar
Insbesondere hier zeigen sich die Vorteile der funktionalen Programmierung. Es wird ein Stream erstellt damit wir nachher funktionale Stream-Operators anwenden können. Wir wollen die Daten aber nicht verändern. Ausserdem wird eine Higher-Order-Function verwendet, nämlich filter und als Argument wird eine Funktion übergeben, genauer gesagt ein Lambda Ausdruck. Zuletzt erstellen wir eine neue Liste für die Daten-Objekte, die unserer Suchanfrage entsprechen. Das Frontend gibt das Query das mit der Car Liste verglichen werden soll dabei in der URL als Parameter mit beim Fetch Aufruf. Ein OnChange Attribut stellt sicher, dass der Wert der Variable query im Frontend immer aktualisiert wird sobald der User die Eingabe ändert.

### Backend

<pre>
<code>
int queryInt = Integer.parseInt(query);
            return cars.stream()
                .filter(car -> 
                    car.getBrand().toUpperCase().contains(query.toUpperCase()) || 
                    car.getModel().toUpperCase().contains(query.toUpperCase()) ||
                    car.getHorsePower() == queryInt
                )
                .collect(Collectors.toList());
</code>
</pre>

### Frontend

<pre>
<code>
<form class="search-form" action="#" method="get"
        onSubmit={handleSearch} 
        >
        <input 
        type="text" 
        onChange={(e) => setQuery(e.target.value)}
        placeholder="Search..."
        aria-label="Suchfeld"
        />
        <button type="submit" aria-label="Suche abschicken"></button>
        </form>
</code>
</pre>

## Paging

## Load Cars

Einfacher Endpunkt um alle Autos zu laden. Im Frontend gibt es einen Button und dieser führt mit OnClick eine Funktion aus beim Klicken des Buttons, der den richtigen Endpoint im Backend anspricht.

### Backend

@GetMapping("cars")
public List<Car> getCars() {
        return (List<Car>) carRepository.findAll();
}

### Frontend

<button onClick={buttonHandler}>load cars</button>