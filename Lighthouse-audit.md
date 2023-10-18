Voor deze deeltaak heb ik de website van werk getest: [De Koffiezaak](https://www.dekoffiezaak.nl/)

![dekoffiezaak_screenshot](https://github.com/gitazeinstra/all-human-wcag-audit/assets/40466580/83e0fe31-b607-4553-bc3f-7861560b94cc)

![lighthouse_koffiezaak](https://github.com/gitazeinstra/all-human-wcag-audit/assets/40466580/2d309d1c-acd1-4004-b8e7-e2a176ba9d3b)

# Probleem 1: Contrast
![contrast](https://github.com/gitazeinstra/all-human-wcag-audit/assets/40466580/caa16b12-b7ce-4941-afba-31c998cd6370)


Het contrast van de onderstaande, in rood gemarkeerde elementen is niet groot genoeg.


![contrast_voorbeeld](https://github.com/gitazeinstra/all-human-wcag-audit/assets/40466580/11cfbfb4-fac3-48da-81ac-18a66840dff8)

Lighthouse gaf als tip om er meer over te leren een hele handige website aan, die ook een tool mee heeft om het contrast tussen twee kleuren te testen. Die geeft dan aan wanneer het contrast volgens de standaarden van WCAG goed of niet goed is.

![contrast_fail](https://github.com/gitazeinstra/all-human-wcag-audit/assets/40466580/bd2801c0-5c9a-4955-8afb-1059e1cef133)
![contrast_pass](https://github.com/gitazeinstra/all-human-wcag-audit/assets/40466580/c2c870fd-48e6-4a21-bdac-9a39f5337eb0)

[https://dequeuniversity.com/rules/axe/4.7/color-contrast](https://dequeuniversity.com/rules/axe/4.7/color-contrast)

**Oplossing**: Eerst testen of het contrast groot genoeg is, daarna de kleur aanpassen in CSS

# Probleem 2: `id` is meerdere keren gebruikt

![id](https://github.com/gitazeinstra/all-human-wcag-audit/assets/40466580/1f294a3f-6adc-4d72-ab56-471bc9baf63f)

Ik heb in de code gezocht naar een dubbele `id`, maar ik heb deze niet kunnen vinden. Ik snap niet helemaal goed wat hij nu aangeeft voor de website. De oplossing zou in ieder geval zijn om zorgvuldig unieke `id`-namen te bedenken. 

# Probleem 3: Headings hebben geen goede volgorde

![headings](https://github.com/gitazeinstra/all-human-wcag-audit/assets/40466580/fe82c21e-499c-464e-9061-d4e911c774ca)


In de onderstaande code zie je dat er twee keer onder elkaar een `h3` wordt gebruikt.

![heading_code](https://github.com/gitazeinstra/all-human-wcag-audit/assets/40466580/0a40b7c9-9270-4ce8-9b99-253b1f813cc6)

Het gaat het om 'Mijn account' en 'Inloggen'.

![heading_voorbeeld](https://github.com/gitazeinstra/all-human-wcag-audit/assets/40466580/4c4c13d9-0af4-4ae8-94fa-62b787709732)


Voor mensen die een goed zicht hebben is dit geen probleem, want het is duidelijk dat 'Mijn account' boven 'Inloggen' staat. Voor slechtziende mensen is dit niet het geval. Een screen reader zal het verschil niet zien tussen de twee `h3`'s. 

**Oplossing:** De onderste `h3` aan te passen naar een `h4`.

# Probleem 4: `a`-element heeft geen goede beschrijving

![a](https://github.com/gitazeinstra/all-human-wcag-audit/assets/40466580/66ed75f4-5d66-465d-b5ff-53f02905849b)

Een screen reader kan nu niet de betekenis van deze link oplezen. 

**Oplossing:** Een `aria-label` toevoegen aan het element die beschrijft wat het doet als je er op zou klikken. 






