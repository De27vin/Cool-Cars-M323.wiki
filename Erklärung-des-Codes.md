## Filter Popup
Das FilterPopup ist ein zentrales UI-Element, das ermöglicht, die angezeigten Daten auf der Seite zu filtern. Diese Funktionalität ist besonders nützlich, wenn der Benutzer nach bestimmten Attributen suchen möchte, wie z.B. der Marke, dem Modell oder der Pferdestärke eines Fahrzeugs.
<br>
Filteroptionen als Auswahlmöglichkeiten: <br>
        Das FilterPopup enthält Radio Buttons, mit denen der Benutzer die Filterkriterien auswählen kann. Diese Kriterien sind in der Regel:<br>
            - Marke (Name des Fahrzeugs),<br>
            - Modell (Fahrzeugmodell),<br>
            - Pferdestärke (Anzahl der PS).<br>
Ebenso kann der Benutzer die Sortierreihenfolge für die Filterung wählen, entweder aufsteigend oder absteigend.

### Backend
```
@GetMapping("cars/sorted")
public List<Car> getSortedCars(
         @RequestParam String criteria,
         @RequestParam String order) {

     if (!criteria.matches("brand|model|horsePower") || !order.matches("asc|desc")) {
            throw new IllegalArgumentException("Invalid sort criteria or order");
     }

     // Create a Sort object
        Sort sort = order.equals("asc")
                ? Sort.by(Sort.Order.asc(criteria))
                : Sort.by(Sort.Order.desc(criteria));

     // Fetch sorted cars
     return (List<Car>) carRepository.findAll(sort);
}
```
### Frontend
```
<FilterPopup onApply={handleFilterApply} />
```

## Search Bar
Insbesondere hier zeigen sich die Vorteile der funktionalen Programmierung. Es wird ein Stream erstellt damit wir nachher funktionale Stream-Operators anwenden können. Wir wollen die Daten aber nicht verändern. Ausserdem wird eine Higher-Order-Function verwendet, nämlich filter und als Argument wird eine Funktion übergeben, genauer gesagt ein Lambda Ausdruck. Zuletzt erstellen wir eine neue Liste für die Daten-Objekte, die unserer Suchanfrage entsprechen. Das Frontend gibt das Query das mit der Car Liste verglichen werden soll dabei in der URL als Parameter mit beim Fetch Aufruf. Ein OnChange Attribut stellt sicher, dass der Wert der Variable query im Frontend immer aktualisiert wird sobald der User die Eingabe ändert.

### Backend

```
int queryInt = Integer.parseInt(query);
            return cars.stream()
                .filter(car -> 
                    car.getBrand().toUpperCase().contains(query.toUpperCase()) || 
                    car.getModel().toUpperCase().contains(query.toUpperCase()) ||
                    car.getHorsePower() == queryInt
                )
                .collect(Collectors.toList());
```

### Frontend

```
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
```

## Load Cars

Einfacher Endpunkt um alle Autos zu laden. Im Frontend gibt es einen Button und dieser führt mit OnClick eine Funktion aus beim Klicken des Buttons, der den richtigen Endpoint im Backend anspricht.

### Backend

```
@GetMapping("cars")
public List<Car> getCars() {
        return (List<Car>) carRepository.findAll();
}
```

### Frontend

```
<button onClick={buttonHandler}>load cars</button>
```

## Paging
Die Implementierung der Paging-Funktion in unserer Anwendung zeigt ebenfalls, wie funktionale Programmierung effizient genutzt wird. Hier verwenden wir Streams, um eine Liste von Daten zu verarbeiten, ohne sie zu verändern. Dabei wenden wir mehrere Stream-Operatoren an, um die Seiten-Paginierung zu realisieren. Anstatt alle Daten auf einmal zu laden, verwenden wir skip() und limit(), um jeweils nur eine bestimmte Anzahl von Einträgen anzuzeigen. Diese Methode verhindert die unnötige Belastung der Anwendung und stellt sicher, dass nur die Daten für die aktuelle Seite verarbeitet werden.

## Backend
```
.skip(page * size)  
.limit(size)
```
## Frontend
```
<div>
 <button onClick={prevPage} disabled={page <= 0}>Previous</button>
 <span>Page {page + 1} of {totalPages}</span>
 <button onClick={nextPage} disabled={page >= totalPages - 1}>Next</button>
</div>
```