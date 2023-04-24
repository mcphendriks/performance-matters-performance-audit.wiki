# Analyseren Dytter 🔍


## Doel van deze opdracht

Leerdoel: Optimizing the Critical render om de renderpresentaties te verbeteren

Einddoel: Het verbeteren van de render presentaties van de site om de conversiepercentage verbeteren.

In deze opdracht ga ik  leren een Performance Audit te doen met PageSpeed Insights, een open-source tool om de performance van websites te testen en te verbeteren. 

## Werkwijze

Opdracht: Doe een Performance Audit op een bestaande website. Gebruik PageSpeed Insights om de audit (test/beoordeling) te doen en documenteer de bevindingen en wat zou kunnen worden verbeterd. 


***

### Analyse
Tijdens de analyse heb ik gebruikt gemaakt van [PageSpeed Insights](https://pagespeed.web.dev) om de performance van een bestaande website te testen. In de tabel staan de bevindingen gedocumenteerd.

**Link resultaten:** [Link](https://pagespeed.web.dev/analysis/https-www-dytter-com/q67no8y6g3?form_factor=mobile)

<img width="600" alt="Screenshot 2023-04-21 at 10 32 55" src="https://user-images.githubusercontent.com/106346778/233587463-92b14363-4c43-45b9-ac60-c62ffadda991.png">



| Analyse Metrics | Bevindingen | Verbetering |
| ------------- | ------------- |------------- |
|LCP| De pagina heeft een LCP van 2,4 s en moet minstens 2.5s zijn om een goede gebruikerservaring te bieden. Dit zou nog verbeterd kunnen worden. In de diagnose staat dat de Afbeelding voor Grootste weergave met content (LCP) is geladen met lazy loading. Daarnaast kan het gebruik van CSS en JS beperkt worden. <img width="400" alt="Screenshot 2023-04-20 at 20 21 09" src="https://user-images.githubusercontent.com/106346778/233453989-c7c8724b-ff69-4e87-b251-5e2741c8a71a.png"><img width="400" alt="Screenshot 2023-04-20 at 20 23 22" src="https://user-images.githubusercontent.com/106346778/233454535-35e6e453-cdbd-447c-9c92-04e2dabb974c.png"><img width="400" alt="Screenshot 2023-04-20 at 20 44 39" src="https://user-images.githubusercontent.com/106346778/233459050-d0bb3d60-7fa0-4337-890d-b2465397b592.png">|[Bron overgebruik lazy loading](https://web.dev/lcp-lazy-loading/?utm_source=lighthouse&utm_medium=lr) Lazy loading is een techniek om te voorkomen dat alle afbeeldingen tegelijkertijd worden geladen, wat kan leiden tot een trage laadtijd en een hoger data verbruik, maar overmatig gebruik kan een negatieve invloed hebben op de prestaties. Kortom,  het gebruik van lazy loading in deze img-tag zorgt er eigenlijk voor een slechtere gebruikerservaring omdat het dus niet direct wordt ingeladen, maar dit juist wel van belang is omdat de afbeelding de belangrijkste content is -> Zie Waterfall|
| CLS | De CLS moet ten minsten 0.1s zijn of minder. Deze website heeft een CLS van 0.2s. CLS betekent meet de onverwachte verschuivingen van elementen op een pagina tijdens het laden en wordt uitgedrukt als een decimaal getal tussen 0 en 1. Een lage CLS-score betekent dat de inhoud van een webpagina tijdens het laden weinig of geen onverwachte [Bron CLS](https://web.dev/cls/).<img width="316" alt="Screenshot 2023-04-20 at 20 51 17" src="https://user-images.githubusercontent.com/106346778/233460540-f9927d11-01a8-42e9-908c-45fcc30a8c94.png"> De Diognose heeft aangegeven dat de afbeelding img-tag geen width en height hebben.<img width="400" alt="Screenshot 2023-04-20 at 21 02 54" src="https://user-images.githubusercontent.com/106346778/233462854-fb1d6816-3fe8-47d8-8a36-0a84a464159a.png">| In het verleden werd er altijd een width en hight toegevoegd aan de img-tag, zodat er voldoende width en height was op de pagina voordat de browser de afbeelding ophaalde. maar toen response werd gebouwd werden widht en height weggelaten en toegevoegd in CSS. Dit is eigenlijk geen goede techniek, want de afbeelding width en height worden dus later ingeladen. Maar toen kwam aspect ratio en aspect ratio zorgt er eigenlijk voor dat de afbeeldingsgroote flexibel wordt voor verschillende schermgroottes. Kortom, aspect-ratio zorgt ervoor dat de afbeelding goed wordt weergegeven en kan meeschalen met de grootte van het scherm. Het toevoegen van de width en height in de img tag helpt bij het laden van de afbeelding, maar beperkt de flexibiliteit van de afbeelding. Door de aspect ratio in CSS toe te voegen, kan de afbeelding zich aanpassen aan verschillende schermformaten en blijven de verhoudingen behouden. [Bron afbeeldingen zonder afmeting in img-tag](https://web.dev/optimize-cls/?utm_source=lighthouse&utm_medium=lr#images-without-dimensions) |  
| FCP  | FCP is een meting van de tijd tussen het moment waarop je op een webpagina komt en het moment waarop de eerste visuele elementen op het scherm verschijnen, zoals afbeeldingen of tekst.<img width="500" alt="Screenshot 2023-04-20 at 21 36 17" src="https://user-images.githubusercontent.com/106346778/233470227-3ec7e127-0c18-41e3-ae7f-62015ecc3cd9.png"> [Bron FCP](https://web.dev/fcp/)|[Bron view unused CSS] Overbodig css properties vermijden. (https://developer.chrome.com/docs/devtools/css/reference/#coverage). De visuele elementen zoals tekst of afbeelding kunnen verminderen worden door de bytes in de bronnen te optimaliseren en een goede volgorde te schrijven.   |
| SI  | De score is te hoog, om een goede score te krijgen moet de laadtijd onder de 4-5 seconden zijn. <img width="500" alt="Screenshot 2023-04-24 at 09 05 07" src="https://user-images.githubusercontent.com/106346778/233923302-dd059af6-846b-4175-82ae-7a14dc02f949.png"> | Om de speed-index score te verbeteren moeten de volgende stappen worden ondernomen: 1. Minimaliseer main work (CSS, Parse HTML&CSS, rendering 2. Verminder de uitvoeringstijd van JS, De uitvoeringstijd in de test is 2.6s, maar dit moet onder de 2s zijn. 3. Zorg dat de tekst al zichtbaar is voor de webfont inlaat, dit doe je door font-display: swap te declareren in CSS [Link ](https://developer.mozilla.org/en-US/docs/Web/CSS/@font-face/font-display)  |
| TBT  | Ik ben het volgende tegengekomen: 1. De impact van code van derden beperken, 2. De tijd verminderen die aan het parseren, compileren en uitvoeren van JS wordt besteed, 3. Verkort JS uitvoeringstijd, 4. Vermijd overbodige grote DOM   |Content Cell  |


De website performance zijn beter op desktop versie dan mobile versie. 

**Waterfall**

<img width="500" alt="Screenshot 2023-04-20 at 20 12 15" src="https://user-images.githubusercontent.com/106346778/233452267-5197f538-f23a-490c-8daf-ffb52b1123bd.png">



 ## Analyseer Metrics:
    ### - Largest Contentful Paint (LCP)

(LCP) meet hoe snel een webpagina laadt. Het meet hoe lang het duurt voordat het grootste element op de pagina (zoals een afbeelding of video) zichtbaar wordt op het scherm. 

Een LCP score van onder de 2 wordt als goed beschouwd.

[Link](https://web.dev/lcp/)

<img width="400" alt="Screenshot 2023-04-21 at 10 35 42" src="https://user-images.githubusercontent.com/106346778/233588424-8e22ac43-44cd-43f2-b4bc-016b7b20c07a.png">


    ### - Cumulative Layout Shift (CLS)
Wanneer de CLS slecht is, zorgt dit voor een onverwachtse beweging op de website, dus als je bijvoorbeeld ergens op klikt maar de muis wordt verplaatst of reageert niet.

(CLS) is een meting die aangeeft hoeveel de pagina onverwacht beweegt tijdens het laden. Dus hoe hoger de CLS-score, hoe frustrerender de gebruikerservaring kan zijn. 

[Link](https://web.dev/cls/)

<img width="400" alt="Screenshot 2023-04-21 at 10 27 59" src="https://user-images.githubusercontent.com/106346778/233586242-50568015-fbcb-4987-acd2-6689453875c5.png">


    ### - First Contentful Paint (FCP)
(FCP) meet hoe snel de eerste inhoud van een webpagina verschijnt. Dit kan bijvoorbeeld tekst zijn, een afbeelding of een ander element. Een goede FCP score betekent dat gebruikers snel iets zien en dat de pagina begint te laden. 

Een goede FCP score is onder de 2-3 seconden.

[Link ](https://web.dev/fcp/)

<img width="400" alt="Screenshot 2023-04-21 at 10 40 02" src="https://user-images.githubusercontent.com/106346778/233589148-385f7b99-568c-40a5-a01f-dfed6d5c3edc.png">


    ### - Speed Index (SI)
(SI) meet de algehele laadsnelheid van een webpagina meet. In tegenstelling (FCP) en (LCP) die enkel de snelheid meten van het eerste of grootste inhoudselement, meet SI hoe snel de hele pagina zichtbaar wordt voor de gebruiker. 

 Een goede SI score is afhankelijk van de grootte van de pagina en de complexiteit ervan, maar over het algemeen wordt een score onder de 4-5 seconden beschouwd als goed.

[Link](https://developer.mozilla.org/en-US/docs/Glossary/Speed_index)

    ### - Total Blocking Time (TBT)
(TBT) meet hoe lang een webpagina onbruikbaar is voor de gebruiker vanwege het laden van de pagina. Dit kan gebeuren wanneer scripts en andere elementen op de pagina de browser blokkeren en de gebruiker niet in staat stellen om te interageren met de pagina totdat deze volledig is geladen. 

Een goede TBT score is afhankelijk van de grootte en complexiteit van de pagina, maar over het algemeen wordt een score onder de 300 milliseconden als goed beschouwd.

<img width="400" alt="Screenshot 2023-04-21 at 10 50 00" src="https://user-images.githubusercontent.com/106346778/233591347-22c370ae-a972-48ab-9ab7-bfc45b79297e.png">



## Feedback retrospect test performance audit

Tijdens de retrospect heb een aantal bevindingen opgemerkt: 

Gebruik webp en avi afbeeldingsformaten, deze afbeeldingen hebben een lage resolutie(GB).
De afbeeldingsformaten laden sneller en minder dataverbruik.  

font-display zorgt ervoor dat de tekst zichtbaar blijft voor de gebruikers. 





Bevindingen: 

#### Bronnen analysefase

- [PageSpeed Insights](https://pagespeed.web.dev)
- [Metrics - Measuring performance and user experience](https://web.dev/metrics/)
- [Web Performance](https://developer.mozilla.org/en-US/docs/Web/Performance)

## Onderzoek Web performance


**1. Wat is web performance?**

Web performance is hoelang het duurt voordat de website gelaten is, interactief en responsive wordt. Daarnaast nog een wat inhoudelijke gebruikersinteracties: 

***

**1. laadtijd verkorten** 
Hoelang duurt het voordat we bestanden die nodig zijn om te de website te downloaden, worden gedownload naar de computer van de gebruiker. 
dit komt meestal door [Latency](https://developer.mozilla.org/en-US/docs/Web/Performance/Understanding_latency). Latency is de tijd die nodig is om een datapakket nodig heeft om van de bron naar bestemming te reizen. Hoe lager de latency, hoe sneller de reactietijd en hoe beter de gebruikerservaring. 

- Oplossing: 

-- Verminder het aantal HTTP-verzoeken, dit kan worden gedaan door afbeeldingen samen te voegen.

-- Optimaliseer afbeeldingen, de groote van het bestand verminderen, Dit kan worden bereikt door bijvoorbeeld de bestandsgrootte te 
verminderen door het formaat te wijzigen, het aantal kleuren te verminderen en het gebruik van het juiste bestandsformaat. (Een richtlijn is om afbeeldingen onder de 100 KB te houden voor optimale laadtijden.)

-- Verminder het aantal externe bronnen: Het gebruik van externe bronnen zoals scripts, stijlen en afbeeldingen van andere domeinen kan de laadtijd van uw website vertragen. 

-- het gebruik van een CDN kan helpen om de laadtijd van een website te versnellen door de inhoud van de website te leveren vanaf een server die zich dichter bij de gebruiker bevindt en door het gebruik van caching en load balancing technologieën.

***

**2. Website zo snel mogelijk bruikbaar maken**

Zorg ervoor dat de website zo snel mogelijk bruikbaar is voor de gebruiker door de assets in een logische volgorde te laden, zodat de gebruiker snel aan de slag kan. Andere assets kunnen dan in de achtergrond blijven laden. Soms worden assets pas geladen wanneer ze daadwerkelijk nodig zijn, dit heet lazy loading. De meting van hoe lang het duurt voordat de website bruikbaar is nadat deze begint te laden, wordt de tijd tot interactie genoemd. 

***

**4. Perceived performance**

Hoe snel een website lijkt voor de gebruiker heeft meer impact op de gebruikerservaring dan hoe snel de website daadwerkelijk is. Hoe de prestaties door de gebruiker worden ervaren, is even belangrijk, of misschien zelfs belangrijker, dan enige objectieve statistiek.

Conclusie hou dus de gebruiker betrokken terwijl ze wachten door bijvoorbeeld een laad spinner te laten zien, of een reeks nuttige hints en tips (of grappen, of wat dan ook dat passend is).

**- Critical Rendering path** 

Wat? =  is de reeks stappen die de browser moet nemen om een webpagina te laden en te renderen. Om de HTML CSS EN JS om te zetten in pixel van het scherm

Hoe? =  Om de reek stappen die de browers neemt om de webpagina in te laten en de HTML CSS Js om te zetten in de pixel van het scherm, moeten we aantal stappen doorlopen:

_**stap 1:  Process HTML markup and build DOM tree:**_ 

<img width="500" src="https://user-images.githubusercontent.com/106346778/232712541-88f7ebb2-89b3-4625-895d-4a179a4b5f8d.jpg">

_**stap 2:  Process CSS markup and build CSSDOM tree:**_ 

<img width="500" src="https://user-images.githubusercontent.com/106346778/232713088-e6b67f57-0729-4f02-8f8f-719bc07e1851.jpg">

_**stap 3:  Combine Dom and CSSOm into render Tree:**_ 

<img width="500" src="https://user-images.githubusercontent.com/106346778/232713454-4ac324f5-0719-4efa-a739-30ad7a7d2406.jpg">

_**stap 4:  Run Layout on render tree to compute geometry of each node:**_ 

_**stap 5:  Finally pain the individual nodes to the screen:**_ 


**CORE WEB VITALS (the metric that matters the most for raking.**

Er is geen enkele statistiek of test die op een site kan worden uitgevoerd om te evalueren hoe een gebruiker zich "voelt". Er zijn echter een aantal statistieken die "nuttige indicatoren" kunnen zijn:

<img width="500" src="https://user-images.githubusercontent.com/106346778/232715717-bfddb08f-2233-49f1-ba55-b0776210dfd0.jpg">

***

**3. Smoothness en interactiviteit**

Voelt de applicatie betrouwbaar en plezierig om te gebruiken? 
Is het scrollen soepel? Kunnen knoppen worden ingedrukt? 
Openen pop-ups snel en zijn de animaties vloeiend? 

Er zijn veel best practices om te overwegen bij het maken van apps die soepel aanvoelen, zoals het gebruik van CSS-animaties in plaats van JavaScript-animaties en het minimaliseren van het aantal repaints dat nodig is door veranderingen in de DOM.

Dit kan onder andere worden bereikt door het minimaliseren van het aantal repaints dat nodig is en het gebruik van CSS-animaties in plaats van JavaScript-animaties.

***

**4. Hoeveel pixels of kB mag mijn afbeelding zijn?**
Een paar handige tips om je afbeeldingen niet onnodig groot te maken:

- Grote afbeeldingen of achtergrondafbeeldingen over het volledige scherm zijn niet meer dan 500 kB.
- Voor een afbeelding over het volledige scherm kun je 1.700 pixels breed aanhouden.
- De meeste afbeeldingen voor je website zijn 300 kB of minder.


**Conclusie**
Waarom is dit zo belangrijk? Hoe Langer de het duurt voordat de website is ingeladen, hoe snel de gebruikers de website verlaten. 

#### Bronnen onderzoekfase: 
- [Web Performance](https://developer.mozilla.org/en-US/docs/Web/Performance)
- [Wat is het verschil tussen mb en gb](https://verschiltussen.com/wat-is-het-verschil-tussen-mb-en-gb/)






## Criteria

P: Je analyseert een vraag, signaleert knelpunten en volgt de aangeboden oplossingsrichting.

Deze opdracht is done als:

- [✅] Er is met PageSpeed Insights een Performance Audit van een bestaande website gedaan
- [✅ ] Het onderzoek is gedocumenteerd in de Wiki van de leertaak