Voor deze deeltaak heb ik de website van werk getest: [De Koffiezaak](https://www.dekoffiezaak.nl/).

![image](https://github.com/gitazeinstra/all-human-wcag-audit/assets/40466580/a8d20e9d-3add-4eb0-b2f5-10e907109c7a)

# Probleem 1: Contrast

![image](https://github.com/gitazeinstra/all-human-wcag-audit/assets/40466580/2e326fa7-ffc9-4c6c-b013-d4dbced0d153)

Het contrast van de onderstaande elementen is niet groot genoeg.

![image](https://github.com/gitazeinstra/all-human-wcag-audit/assets/40466580/9a49f56a-c2c0-45ff-8eae-82d1ef0a07dd) \
![image](https://github.com/gitazeinstra/all-human-wcag-audit/assets/40466580/0d952598-cb48-4342-a73e-da16b9bb7843) \

Lighthouse gaf als tip om er meer over te leren een hele handige website aan, die ook een tool mee heeft om het contrast tussen twee kleuren te testen. Die geeft dan aan wanneer het contrast volgens de standaarden van WCAG goed of niet goed is.

![image](https://github.com/gitazeinstra/all-human-wcag-audit/assets/40466580/dec88b20-7204-4c0a-88b0-9b2d41e70777) \
![image](https://github.com/gitazeinstra/all-human-wcag-audit/assets/40466580/06160421-3c4e-4966-9050-49e45c16c05d) \

[https://dequeuniversity.com/rules/axe/4.7/color-contrast](https://dequeuniversity.com/rules/axe/4.7/color-contrast)

**Oplossing**: Eerst testen of het contrast groot genoeg is, daarna de kleur aanpassen in CSS

# Probleem 2: `id` is meerdere keren gebruikt

![image](https://github.com/gitazeinstra/all-human-wcag-audit/assets/40466580/7f8c6316-704b-467f-9484-80c219c211a5)

Ik heb in de code gezocht naar een dubbele `id`, maar ik heb deze niet kunnen vinden. Ik snap niet helemaal goed wat hij nu aangeeft voor de website. De oplossing zou in ieder geval zijn om zorgvuldig unieke `id`-namen te bedenken. 

# Probleem 3: Headings hebben geen goede volgorde

![image](https://github.com/gitazeinstra/all-human-wcag-audit/assets/40466580/20724b22-a888-405c-9619-de7a06dae290)

In de onderstaande code zie je dat er twee keer onder elkaar een `h3` wordt gebruikt. \ 

![image](https://github.com/gitazeinstra/all-human-wcag-audit/assets/40466580/c98b6982-7a08-4e50-bec3-0d1aaa8b43a5) \

Het gaat het om 'Mijn account' en 'Inloggen'. \ 

![image](https://github.com/gitazeinstra/all-human-wcag-audit/assets/40466580/5340b01e-d193-4120-badf-12a7affc9ee0) \

Voor mensen die een goed zicht hebben is dit geen probleem, want het is duidelijk dat 'Mijn account' boven 'Inloggen' staat. Voor slechtziende mensen is dit niet het geval. Een screen reader zal het verschil niet zien tussen de twee `h3`'s. 

**Oplossing:** De onderste `h3` aan te passen naar een `h4`.

# Probleem 4: `a`-element heeft geen goede beschrijving
![image](https://github.com/gitazeinstra/all-human-wcag-audit/assets/40466580/21f6f1e4-6c49-41ee-92f9-19fab640b607)

Een screen reader kan nu niet de betekenis van deze link oplezen. 

**Oplossing:** Een `aria-label` toevoegen aan het element die beschrijft wat het doet als je er op zou klikken. 






