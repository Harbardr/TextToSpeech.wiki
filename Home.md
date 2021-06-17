`//exemple très basique qui écoute et relance l'écoute en boucle.`
`let recognition = new webkitSpeechRecognition();`
`recognition.continuous = true;`
`recognition.interimResults = true;`
`recognition.lang = "fr-FR";`
`recognition.onresult = async (event) => {`
    `let finalText= "";//Contient le texte corrigé ~1s après avoir fini de parler`
    `let tempText = "";//Contient le flow de texte`
    `for (let i = event.resultIndex; i < event.results.length; i++) {`
        `if(event.results[i].isFinal) {`
            `finalText = event.results[i][0].transcript;`
        `}else{`
            `tempText += event.results[i][0].transcript;`
        `}`
    `}`
    `if(finalText.length > 0) {`
        `//Fais ce que tu veux là avec le texte !`
    `}`
`};`
 
`recognition.onend = (e) => {`
    `// console.log("ON END");`
    `recognition.start();//Relance l'écoute`
`};`
 
`recognition.onspeechend = () => {`
    `// console.log("SPEECH END");`
`};`
 
`recognition.onerror = (e) => {`
    `// console.log("ON ERROR", e);`
`}`
 
`recognition.start();`