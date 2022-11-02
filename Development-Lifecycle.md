# Analyseren



# Ontwerpen


# Bouwen

Om de toegankelijkheid op mijn pagina te verbeteren heb ik zelf een focus style gemaakt. Deze is in de kleur van de huisstijl en valt erg op door het contrast met de paarse kleur van de pagina. Dit is de code:

`:focus {
  outline: 2px solid var(--accent-color);
  border-radius: 0.2rem;
  box-shadow: rgba(0, 0, 0, 0.35) 0px 5px 15px;
}`

Zo ziet het er dan uit:

<img src="https://user-images.githubusercontent.com/112859814/199456647-e79de6d2-a982-4f17-89d5-471081c949de.png" alt="Voorbeeld eigen focusstijl" width=50%/>

Ook heb ik de kleur van de `:hover` over de navigatie aangepast. Deze kleur had een slecht contrast met de achtergrond. De kleur van de `:hover` is nu dezelfde kleur als die van de `:focus`.

# Testen

**Kleurcontrast**

Na de uitleg over kleurgebruik en contrast ben ik mijn pagina gaan testen op deze aspecten. Dit zijn de resultaten:

<img src="https://user-images.githubusercontent.com/112859814/197980240-6ba5a90f-9d90-44b9-a191-278d692d5c3d.png" alt="Resultaten kleur contrast" width=20%/>
<img src="https://user-images.githubusercontent.com/112859814/197980246-aef36d6c-7ab1-48f5-a43c-53b74d58c769.png" alt="Resultaten kleur contrast" width=20%/>
<img src="https://user-images.githubusercontent.com/112859814/197980248-182b6977-b096-497e-aaaa-a2c8d7d63cd7.png" alt="Resultaten kleur contrast" width=20%/>
<img src="https://user-images.githubusercontent.com/112859814/199455913-f3e6aadf-4be5-4878-8dba-631dc557463a.png" alt="Resultaten kleur contrast" width=20%/>

**Toegankelijkheid**

Ook heb ik een lighthouse test gedaan. De resultaten zie je hier:

<img src="https://user-images.githubusercontent.com/112859814/197982225-80171bed-fb71-4706-8cbc-2f1be2b32fc6.png" alt="Resultaten lighthouse" width=25%/>

Daarnaast werkt de site prima als je er met 'tab' doorheen gaat. Er verschijnt een focus rand bij het onderdeel waar je bent.

Met een screenreader werkt alles zoals ik had verwacht. Aan de route linkjes heb ik nog een `aria-label` toegevoegd ter verduidelijking.

# Integreren

