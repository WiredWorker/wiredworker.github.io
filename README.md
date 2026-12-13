# wiredworker.github.io

Kleine GitHub Pages-site met één taak: de publieke sleutel serveren die Tesla nodig heeft voor de koppeling met Home Assistant (Tesla Fleet API).

| Bestand | Waarom |
| --- | --- |
| `.well-known/appspecific/com.tesla.3p.public-key.pem` | De publieke sleutel van Home Assistant. Tesla haalt hem op van `https://wiredworker.github.io/.well-known/appspecific/com.tesla.3p.public-key.pem`. **Niet verwijderen of verplaatsen**, anders werkt de Tesla-koppeling niet meer. |
| `.nojekyll` | Zorgt dat GitHub Pages mappen die met een punt beginnen (zoals `.well-known`) ook echt publiceert. Niet verwijderen. |
| `index.html` | Lege startpagina. |

Het gaat om een *publieke* sleutel; die mag openbaar zijn. De bijbehorende privésleutel staat alleen in Home Assistant en hoort nooit in deze repository.
