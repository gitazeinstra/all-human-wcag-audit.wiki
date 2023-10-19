Voor de handmatige test heb ik de checklist van [The A11Y Project](https://www.a11yproject.com/) gebruikt. Ik heb ook hier de website van [De Koffiezaak](https://www.dekoffiezaak.nl/) gebruikt.

# Keyboard test

![a11y_keyboard](https://github.com/gitazeinstra/all-human-wcag-audit/assets/40466580/f79f1416-9259-456b-8f1f-fa1ad25bb571)

Voor dit criterium ben ik door de website heen gegaan met de tab key.

Allereerst verschijnt deze button links boven in het scherm. Deze brengt je naar de tekst die midden op de pagina staat.

![hoofdtekst](https://github.com/gitazeinstra/all-human-wcag-audit/assets/40466580/dc615d62-769c-4138-aa6f-6282920f3f91)

Dan opent de 'Winkelwagen' rechts in het scherm. Wat ik bijzonder vindt, aangezien er geen enkele knop is waar je met de muis op kan klikken om dat te openen. Op de afbeelding zie je dat het artikel in de winkelwagen gefocused is door de gestippelde outline. Vervolgens kom je op de 'Winkelwagen' button. Dit zie je alleen niet, waardoor je geen idee heb of de button nou gefocused is of niet. Na een nieuwe tab sluit de 'Winkelwagen' weer.

![winkelwagen](https://github.com/gitazeinstra/all-human-wcag-audit/assets/40466580/26c2d867-ff44-4698-94bf-669c9970ada8)

Daarna gaan we naar het navigatiemenu. De witte gestippelde outline laat nu zien dat dat element gefocused is.

![nav_1](https://github.com/gitazeinstra/all-human-wcag-audit/assets/40466580/81c6d942-b006-4080-8b24-a5c004c7d254)

Vervolgens gaat de tab door naar de volgende element in het menu. Ik vind dat de witte gestippelde outline helemaal duidelijk genoeg is.

![nav_2](https://github.com/gitazeinstra/all-human-wcag-audit/assets/40466580/c2442831-df8f-4def-b7ae-1cb963aaf1f1)

In de onderstaande afbeelding is namelijk het tweede element uit de dropdown geselecteerd. Je moet alleen wel net weten dat je op de bovenste lijn moet letten.

![nav_3](https://github.com/gitazeinstra/all-human-wcag-audit/assets/40466580/94236b35-d61b-4c81-bf9b-00dff8c92c91)

Als je door het hele menu door bent getapt ga je een stukje naar beneden zodat je meer van de website kan lezen. Een nieuwe tab focused nu op de linkjes in de tekst.

![link_1](https://github.com/gitazeinstra/all-human-wcag-audit/assets/40466580/5073afc1-6005-421f-990d-581418208832)
![link_2](https://github.com/gitazeinstra/all-human-wcag-audit/assets/40466580/c04ebe38-c41d-4cb1-9d9b-93668ffa413e)

Daarna ga je door naar het inlog menu. De invoer voor je gebruikersnaam en wachtwoord is een stuk duidelijker, i.p.v. een dunne gestippelde uitline is het nu een solide dikke outline. Hierna heeft 'Wachtwoord vergeten' weer een zwart gestippele outline.

![inloggen](https://github.com/gitazeinstra/all-human-wcag-audit/assets/40466580/044fdd01-9503-42cb-bd3e-276f822d0b8d)

Vervolgens hebben we weer een paar donkere buttons. Dat ze zijn gefocused is gewoon echt niet te zien. Ik heb wel na een paar keer er door heen getabt te hebben gezien dat de buttons ietjes, maar dan ook echt de nadruk op ietjes, donkerder worden. Maar dit is echt bijna niet te zien

![button](https://github.com/gitazeinstra/all-human-wcag-audit/assets/40466580/33e9ecc1-e6fd-4061-903b-094db5e0d354)

De rest van de website gaat op dezelfde manier als wat ik hierboven allemaal heb beschreven. Je kan op een logische manier door de website heen tabben.

## Screen reader
Ik heb de onderstaande extensie gebruikt om de website met een screen reader te testen.

![Screen_reader](https://github.com/gitazeinstra/all-human-wcag-audit/assets/40466580/b88b7965-318d-4dbe-b335-df0f0594f252)

Er zijn een aantal dingen mij op gevallen. De buitenste twee foto's uit het rijtje hebben geen alt tag. 

![alt_1](https://github.com/gitazeinstra/all-human-wcag-audit/assets/40466580/50bbc4e4-5cf1-48d0-b0f2-f742e9d07f31)

De twee middelste foto's hebben wel een alt tag. Maar ik denk niet dat die goed zijn.

![alt_2](https://github.com/gitazeinstra/all-human-wcag-audit/assets/40466580/06d7b94a-07b8-45e9-b684-5104ef0007eb)

Ook de onderstaande foto had geen alt tag.

![alt_3](https://github.com/gitazeinstra/all-human-wcag-audit/assets/40466580/4389c445-a174-4da4-83fd-c9639cb3d436)

De titel en de knop om te bestellen delen de zelfde naam. Ik denk dat dat duidelijker kan. Bijvoorbeeld: 'Naar winkelwagen', voor een betere onderscheid tussen de titel en de knop.

![winkelwagen_2](https://github.com/gitazeinstra/all-human-wcag-audit/assets/40466580/2f2618b3-9cc8-478c-abef-a4452b004cd6)

De website van de Koffiezaak heeft deze Facebook link links onderin op hun pagina. Dit had ook bijvoorbeeld: 'Like ons op Facebook' of iets in die richting kunnen zijn. Want nu noemt de screen reader de hele link op, terwijl dat geen nuttige informatie is. 

![facebook](https://github.com/gitazeinstra/all-human-wcag-audit/assets/40466580/6db61fc5-0adf-4472-ac5f-bb30830c2187)

Tot slot, waarvan ik denk dat dit niet hoort is dat als de screen reader over sommige interactieve elementen gaat, zoals een input of button, leest hij achteraf: 'toegangscode: C' op. 

## Interactive elements.

Zoals al bij de keyboard test aangegeven, is het niet heel goed duidelijk wanneer een element actief is. Het verschil in kleur is minimaal. Eén van deze twee buttons is actief. 'Inloggen' is echt een héél klein beetje donkerder.

![buttons](https://github.com/gitazeinstra/all-human-wcag-audit/assets/40466580/ecbca97b-6b0d-4467-89ae-4e2cc6523af4)

Wat wel goed is, is dat elke button dezelfde style heeft. Dus het is wel herkenbaar dat het om een button gaat. Het kleurverschil had alleen wel wat groter mogen zijn. 

De links op deze website zijn herkenbaar door een underline. Dat is goed, want dat maakt duidelijk dat je er iets mee kan. Want wel verwarrend kan zijn is dat er een stukje tekst is dat ook een underline heeft. Dit kan verwarrend zijn, want bij de laatste kan je er dus niet op klikken. 

![links](https://github.com/gitazeinstra/all-human-wcag-audit/assets/40466580/eea22a64-897f-4dca-9aa5-7f408da38053)

Het zou beter zijn om in de tekst consistenter te zijn in om bijvoorbeeld bold voor tekst met een nadruk te houden en een underline voor de links. Maar niet alles door elkaar zoals hier boven. 

Wat wel goed is, is dat duidelijk is dat de onderstaande foto een zoekbalk is. 

![Zoekbalk](https://github.com/gitazeinstra/all-human-wcag-audit/assets/40466580/4c930c6d-0434-4cd2-b608-6759bfc652cf)

## Headings & landmarks

In de lighthouse test was ook al duidelijk geworden dat 'Mijn account' en 'Inloggen' allebei een `h3` zijn. Dit is niet goed. 'Inloggen' had een `h4` moeten zijn dan. Na het inspecteren ben ik er achtergekomen dat eigen voor bijna alle titels een `h3` is gemaakt. Ik kan geen `h2` vinden. De juiste volgorde zou dan `h2` > `h3` moeten zijn.

Ik heb geprobeerd om met de screen reader via buttons en kopjes te navigeren. Dit gaat niet heel soepel. De enige knop is eigen de button voor 'Inloggen
'. De rest zijn links. De screen reader onderscheidt dit dus. Als je via buttons zou willen navigeren kom je dus alleen bij 'Inloggen' Als je door de andere buttons wil navigeren moet je elke link af op de website. Navigeren door kopjes gaat gewoon op volgorde, aangezien toch alles een `h3` is. De hele website bestaat uit `div`'s en is dus niet semantisch. Ook zijn er geen roles toegewezen aan de `div`'s. Een screen reader kan dus niet naar specifieke landmark springen, waardoor de gebruiker geforceerd wordt om door de hele pagina te gaan. 


