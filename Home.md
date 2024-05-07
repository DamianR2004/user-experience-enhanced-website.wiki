# 15 April

## Analyseren

Op deze dag is er met de mensen van Funda gekeken welke states er moeten worden gebruikt. Ik was deze dag ziek en was er daardoor helaas niet bij. Hieronder heb ik wel een foto neergezet vaan het resultaat:


![Image (2)](https://github.com/DamianR2004/user-experience-enhanced-website/assets/144007686/981b36ba-7cd8-40b7-8ddd-5efc8b37c002)


# 17 April

## Ontwerpen

Ik ben bezig geweest met hetzelfde element, dus heb ik geen nieuwe schetsen gemaakt.

https://github.com/DamianR2004/the-web-is-for-everyone-interactive-functionality/wiki#ontwerpen




# 22 April

Op deze dag kregen we uitleg over hoe je een website op het gebied van performance kan verbeteren. Ik heb voornamelijk gefocust op het inladen van de fotos op mijn pagina.


## Bouwen

Van tevoren had ik even uitgetest hoe snel de images inladen als er gebruik wordt gemaakt van een traag 3G netwerk. 
Dit deed er erg lang over dus heb ik gebruik gemaakt van lazy loading.

Lazy loading zorgt ervoor dat de elementen pas worden 'ingeladen' als de gebruiker ze in beeld krijgt. Het voordeel hiervan is dat de pagina aan het begin een heel stuk sneller kan inladen. 

Ik heb ook nog even een performance test laten lopen op deze pagina. Hier kwam het volgende uit:

<img width="512" alt="Scherm­afbeelding 2024-04-25 om 15 42 19" src="https://github.com/DamianR2004/user-experience-enhanced-website/assets/144007686/fb41c137-04ab-4192-a7e5-cd812f0bcb9e">

<img width="512" alt="Scherm­afbeelding 2024-04-25 om 15 42 31" src="https://github.com/DamianR2004/user-experience-enhanced-website/assets/144007686/67c333b2-22f2-48b4-a48b-ca3f7ecdfdcc">


Uiteindelijk kreeg ik een performance score van 91, wat natuurlijk niet heel slecht is. Maar er zijn nog dingen te verbeteren zoals:

**Moderne indelingen van afbeeldingen.**

Door een ander type afbeelding te gebruiken kunnen de images nog sneller worden ingeladen. 
Vooral mensen die een trage verbinden hebben kunnen hier last van hebben. Hieronder heb ik het stukje code neergezet dat ik heb gebruikt:

```<img class="image-size" src="https://fdnd-agency.directus.app/assets/<%= house.f_houses_id.poster_image.id %>" loading="lazy" width="<%= house.f_houses_id.poster_image.width %>" height="<%= house.f_houses_id.poster_image.height %>"> </li>```

[MDN Lazy Loading](https://developer.mozilla.org/en-US/docs/Web/Performance/Lazy_loading)

# 25 April

## Bouwen

Op deze dag ben ik verder gegaan met het verbeteren van de performance voor mijn images op de huizenpagina. Nadat ik heb geleerd dat je andere format-types kan gebruiken zoals avif en webp. 

**Avif en webp:**

De voordelen van deze 2 formats is dat ze soms 50% kleiner zijn dan een jpg of jpeg, dus laden ze ook een heel stuk sneller in. 
Ik heb ook nog even op caniuse gekeken hoe ze ondersteund worden en dat is nu best goed. Zo wordt Avif op bijna elke browser al ondersteund en webp op alles sinds 2022. 

<img width="512" alt="Scherm­afbeelding 2024-04-25 om 22 13 21" src="https://github.com/DamianR2004/user-experience-enhanced-website/assets/144007686/9029bde1-f20b-40e3-b9bc-73feb0a16d3f">
<img width="512" alt="Scherm­afbeelding 2024-04-25 om 22 13 08" src="https://github.com/DamianR2004/user-experience-enhanced-website/assets/144007686/8109d73f-377c-46a5-ba68-64060bd9c4b2">


Daarnaast heb ik ook nog een test laten lopen nadat ik dit heb aangepast en daar kwam een score van 99 uit. Een tip die ik van de devtools kreeg was om het formaat van deze images aan te passen. Ik heb alleen geen idee of dit door de plaatjes van directus komt.

<img width="512" alt="Scherm­afbeelding 2024-04-25 om 22 27 18" src="https://github.com/DamianR2004/user-experience-enhanced-website/assets/144007686/6e0cddb9-ee14-4383-a051-398f454f4479">

<img width="512" alt="Scherm­afbeelding 2024-04-25 om 15 44 29" src="https://github.com/DamianR2004/user-experience-enhanced-website/assets/144007686/1fff1527-fb23-4932-82c1-d420507e7c21">


Voor de code heb ik gebruik gemaakt van een ```picture``` element met daarbinnen 2 ```source``` elementen en een ```img``` element. Ik heb binnen de source gekozen voor zowel een avif als een webp en daarnaast nog een img. 
Mocht dan de avif en daarna de webp niet werken in die browser is er nog een fallback. Hier zit dan nog steeds de lazy loading in. Hieronder heb ik de code neergezet:

```
<picture>
<source srcset="https://fdnd-agency.directus.app/assets/<%=house.f_houses_id.poster_image.id %>?format=avif" type="image/avif">
<source srcset="https://fdnd-agency.directus.app/assets/<%=house.f_houses_id.poster_image.id %>?format=webp" type="image/webp">
<img class="image-size" src="https://fdnd-agency.directus.app/assets/<%= house.f_houses_id.poster_image.id %>"loading="lazy" width="<%= house.f_houses_id.poster_image.width %>" height="<%= house.f_houses_id.poster_image.height %>"> </li>
</picture>
```
