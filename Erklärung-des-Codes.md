## Filter Popup

## Search Bar
Insbesondere hier zeigen sich die Vorteile der funktionalen Programmierung. Es wird ein Stream erstellt damit wir nachher funktionale Stream-Operators anwenden können. Wir wollen die Daten aber nicht verändern. Ausserdem wird eine Higher-Order-Function verwendet, nämlich filter und als Argument wird eine Funktion übergeben, genauer gesagt ein Lambda Ausdruck. Zuletzt erstellen wir eine neue Liste für die Daten-Objekte, die unserer Suchanfrage entsprechen

### Backend

int queryInt = Integer.parseInt(query);
            return cars.stream()
                .filter(car -> 
                    car.getBrand().toUpperCase().contains(query.toUpperCase()) || 
                    car.getModel().toUpperCase().contains(query.toUpperCase()) ||
                    car.getHorsePower() == queryInt
                )
                .collect(Collectors.toList());

### Frontend


## Paging

## Load Cars
Einfacher 
@GetMapping("cars")
public List<Car> getCars() {
        return (List<Car>) carRepository.findAll();
}