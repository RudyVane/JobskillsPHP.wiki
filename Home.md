Het doel van deze applicatie was om vacatureteksten en CV's te vergelijken, daar de overeenkomende vaardigheden uit te halen en een percentage te berekenen hoe goed de vacature aansluit op jouw CV. Tevens moet de applicatie een motivatiebrief schrijven die jouw vaardigheden beschrijft en afzet tegen de gevraagde vaardigheden.

Ik ben begonnen om de html code te schrijven om de vacaturetekst of de url van de vacature in te voeren en daarna je eigen CV.
In PHP worden beide teksten gestuurd naar een apihandler.
Deze apihandler bekijkt eerst of de vacature een platte tekst bevat of een url. In geval van een url wordt de tekst gescraped van de website.
Daarna heb ik een AI methode geschreven die een verzoek stuurt naar openai. Eerst stuur ik de vacaturetekst met de opdracht daar alle gevraagde vaardigheden uit te filteren en de response sla ik op in een arraystring. Vervolgens doe ik hetzelfde met het CV. Beide strings laat ik door AI met elkaar vergelijken en de overeenkomende vaardigheden opslaan in een nieuwe arraystring. Als laatste vraag ik AI om de ontbrekende vaardigheden eruit te halen en voor elke ontbrekende vaardigheid aan te geven op welke manier die alsnog verkregen kan worden.
Al deze informatie wordt doorgestuurd naar een nieuwe pagina die in flexcontainers worden getoond.

Op dezelfde manier laat ik AI ook een motivatiebrief schrijven.
In eerste instantie heb ik GPT-3.5 turbo gebruikt als taalmodel, later heb ik dat gewijzigd in GPT-4, die accurater bleek te zijn.

Tijdens het testen heb ik gemerkt dat de prompts niet altijd even duidelijk waren en de resultaten niet klopten. Door te schaven aan de prompts heb ik een bevredigend resultaat behaald. Ook heb ik de prompts uit de code gehaald en als aparte files in de directory geplaatst met in de code een verwijzing hiernaar. Dit vergemakkelijkte het aanpassen van de prompts.

Omdat het denken van AI enige tijd in beslag neemt heb ik op de eerste pagina een spiiner geplaatst met de tekst; ' Ik ben aan het denken...', zodat de gebruiker weet dat-ie even geduld moet hebben.

Omdat de api-key kosten met zich meebrengt is de test website momenteel niet meer werkend.
Ook is ChatGPT inmiddels verder ontwikkeld en kan hetzelfde resultaat bereikt worden binnen de website van OpenAI.


