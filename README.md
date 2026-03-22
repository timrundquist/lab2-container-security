##Reflektion
I denna labb fick jag en inblick i hur viktigt det är att säkra cointainer images, för att säkra en image identifierar man och åtgärdar sårbarheter.
Trivy fick mig att inse att även "vanliga" och "simpla" appar kan innehålla många sårbarheter om man använder gamla images. Efter att jag härdade Dockerfilen så jag verkligen vilken skillnad man kan göra på sina images.

Jag fick också lära mig att SBOM är viktigt med tanke på att man får insyn i alla komponenter i cointainer:n och detta gör så att det blir enklare att hitta och identifiera sårbarheter. Detta är extra viktigt inom supply chain security där beroenden kan ha otroligt stora risker.

Till sist visade Gatekeeper hur policy enforcement används för att stoppa konfigurationer som är sårbara i kubernetes.  Eftersom det görs automatiskt blir säkerheten en integrerad del av deployment istället för något som läggs till i efterhand
