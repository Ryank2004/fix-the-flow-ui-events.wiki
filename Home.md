Welkom op mijn wiki van de deeltaak fix-the-flow-ui-events

Op websites zijn veel verschillende vormen van interactie met gebruikers mogelijk. Deze worden UI Events genoemd en logischerwijs heet de verzameling van al die vormen van interactie de UI Events API. Als frontender wordt je geacht deze API te beheersen. In deze opdracht maak ik verschillende interacties met JavaScript en werk volgens de DLC.

<img width="632" alt="Screenshot 2023-12-11 at 11 26 05" src="https://github.com/Ryank2004/fix-the-flow-ui-events/assets/25478764/0d2eb5c3-1a80-4cd6-8f3b-8681fab09e17">
<br>
<br>

**Analyseren**

Voor de eerste knop ging ik me goed inlezen over UI events. Ik bekeek ook eerst even de voorbeeld knop van Justus om te begrijpen hoe het in elkaar zat. Daaruit snapte ik hoe je de classes kan aanmaken en dan met het Javascript 3 stappenplan kan verbinden met je button. <br>
stap 1 = wijs een DOM element aan een variabele <br>
stap 2 = maak een addEventListener aan <br>
stap 3 = schrijf je functie <br>
<br>

### Button 1 <br>
![IMG_0219](https://github.com/Ryank2004/fix-the-flow-ui-events/assets/25478764/9475973e-ebd2-495b-ac32-787d34fc8419)
<br>
<br>
**Ontwerpen** <br>

Bij de eerste button ga ik gebruik maken van de 'click' functie.
Wanneer iemand dan op mijn knop klikt, dan word hij breeder en blijft de tekst in het midden. <br>

**Bouwen** <br>

Voor het bouwen maak ik eerst een CSS class die ik ga toepassen op de button. Die ziet er zo uit: <br>
```CSS
.sizeBigger{
width: 12em;
text-align: center;
}
```
<br>

Vervolgens loop ik de 3 stappen van de JavaScript door. <br>

stap 1 = wijs een DOM element aan een variabele <br>
stap 2 = maak een addEventListener aan <br>
stap 3 = schrijf je functie <br>

```JavaScript
let frontend = document.querySelector('a:nth-of-type(1)')
console.log("frontend",frontend)

frontend.addEventListener('click', function() {
  frontend.classList.toggle('sizeBigger')
})
```

Door de click function, luistert de JavaScript nu naar een klik op de button. Met de toggle event voeg je daarmee een class toe aan de button, deze word dan weer verwijderd bij nog een klik.
### Button 2 & 3<br>
![IMG_0220](https://github.com/Ryank2004/fix-the-flow-ui-events/assets/25478764/01475a84-6b7f-4908-950f-9a7b476ff115)
<br>

Hier zie je de schetsen van button 2 & 3. De tweede button veranderd van achtergrondkleur als je de toets 'x' intoetst. Deze veranderd weer terug als je er nog een keer op klikt. <br>
De derde button gaat met een dubbele click draaien. Eigenlijk hetzelfde als de 'click' functie. <br>

**Bouwen button 2**
<br>

Bij deze liep ik al snel vast. Het werkte, maar ik moest eerst op de button klikken voordat hij werkte met de 'x' knop.
Daarom is de addEventListener nu verbonden aan document. Dit betekend dat het hele document focus heeft voor de actie.
Om een specifieke key te kiezen moet je if (event.key === 'x') typen. Daarna schrijf ik weer een toggle functie voor de achtergrondkleur
<br>
```JavaScript
let design = document.querySelector('a:nth-of-type(2)')
console.log("design", design)

document.addEventListener('keydown', keyX)

function keyX(event) {

    if (event.key === 'x') {
        design.classList.toggle('backgroundColor');
    }
}
```
![IMG_0221](https://github.com/Ryank2004/fix-the-flow-ui-events/assets/25478764/263edfad-2d13-432a-b68f-dd4e30847ab4)
![IMG_0222](https://github.com/Ryank2004/fix-the-flow-ui-events/assets/25478764/0479f8db-354f-400e-867f-57772ae118c2)

 
![IMG_0223](https://github.com/Ryank2004/fix-the-flow-ui-events/assets/25478764/5f01a128-04cc-48a7-bcf1-00947bd1c037)

![IMG_0224](https://github.com/Ryank2004/fix-the-flow-ui-events/assets/25478764/d6e970ad-91ed-4945-881d-40ad988972b9)
