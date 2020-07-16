Het maken van een email template met HTML is anders dan het maken van een webpagina. Email clients lopen een stuk achter in de ontwikkeling en veel functionaliteiten worden nog niet ondersteund. Zelf ben ik nu ongeveer anderhalf jaar bezig met het maken van email templates, meestal is dit voor nieuwsbrieven van bedrijven. In deze anderhalf jaar heb ik ervaring opgedaan voor het maken van een email template. In dit artikel bespreek ik de Do's en Don'ts voor het maken van een email template, ook kan je na het lezen van dit artikel een eigen template maken.

## Typografie

Bij het maken is het vaak verleidelijk om een custom font te gebruiken, vaak wil je dezelfde look and feel behouden binnen je email zodat klanten de stijl herkennen. Toch moet je het gebruik van aangepaste lettertypen vermijden. Aangepaste lettertypestapels worden momenteel niet ondersteund door de meest populaire e-mailclients, dus het is belangrijk om alleen websafe lettertypen te gebruiken. Voor het maken van een email template kan je Arial Black, Lucinda Grande, Tahoma, Trebuchet, Verdana, Georgia, Palatino, Times New Roman, Courier New, Courier en Impact gebruiken.

## HTML & CSS

#### Layout

Het lastige aan het maken van een email template is dat een CSS layout in de meeste gevallen niet zal werken. Margin wordt in bijna geen enkele client ondersteund en padding wordt vaak enkel op table elementen ondersteund. Gmail en outlook hebben ook veel problemen met float, margin en padding, terwijl dit erg populaire clients zijn. Om te zorgen dat je toch een mooie template kan maken, die er in elke client goed uit ziet, gebruik je dus table elementen. 

#### Styling

Sommige CSS properties die in de browser werken, werken niet in de email clients. Een voorbeeld hiervan is background-image. Background-image wordt in veel clients niet of enkel deels ondersteund, wanneer je dit zal gebruiken is het resultaat meestal niet als gewenst. Zorg ervoor dat wanneer je niet zeker bent of je een propertie kan gebruiken, dit eerst checkt op [Can I email](https://www.caniemail.com/). Can I email geeft een goed beeld of je bepaalde properties kan gebruiken, wanneer iets deels wordt ondersteund, raad ik af om dit te gebruiken.

![image](https://user-images.githubusercontent.com/43671292/87645500-dc42dc80-c74d-11ea-81da-422846fc94ba.png)

## Content first

Zorg ervoor dat de content op zich altijd al voldoende is voor je nieuwsbrief. Afbeeldingen moeten hier enkel iets aan toevoegen, maar deze mogen niet noodzakelijk zijn. Wanneer iemand een email in zijn client binnenkrijgt, zullen de afbeeldingen vaak niet ingeladen zijn. Pas wanneer de gebruiker toestemming geeft om de afbeeldingen te downloaden zal dit gebeuren. Een grote fout die vaak gemaakt wordt is om een afbeelding als button te gebruiken, omdat je zo meer mogelijkheden hebt voor stijling, doe dit nooit! Op deze manier zal de button pas zichtbaar zijn wanneer de afbeeldingen gedownload worden, wat soms niet gebeurt.
 
## Zelf een template maken

Om het maken van een email template goed te begrijpen, zullen we nu de volgende template gaan maken. Hierbij zal stap voor stap uitgelegd worden hoe je dit in elkaar zet.