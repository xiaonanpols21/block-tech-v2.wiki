# Linters

## Write about how you implemented linters and how you researched them.

**What linters did you research and why did you chose a specific linter to install into your project?**

*EJS Lint*

- EJS-Lint analyseert script let-tags ( <%, %>, <%_, _%>, en -%>) en expressietags ( <%=en <%-).
- Linter probeert niet controleren op niet-gesloten EJS-tags. 
- Het zal een foutmelding geven als het standaard een oude stijl includes ( <% include filename %>) tegenkomt, maar zal ze tolereren als de --preprocessor-include/ preprocessor Include optie is ingesteld. Het pluist geen opgenomen bestanden, ongeacht de methode van opname.

*ES Lint*

- Find problems
    - ESLint analyseert uw code statisch om snel problemen te vinden. ESLint is ingebouwd in de meeste teksteditors en u kunt ESLint gebruiken als onderdeel van uw continue integratiepijplijn.
- Fix automatically
    - Veel problemen die ESLint vindt, kunnen automatisch worden opgelost. ESLint-fixes zijn syntaxisbewust, dus u zult geen fouten ervaren die worden geïntroduceerd door traditionele zoek-en-vervang-algoritmen.
- Customize
    - Verwerk code vooraf, gebruik aangepaste parsers en schrijf uw eigen regels die naast de ingebouwde regels van ESlint werken. U kunt ESLint aanpassen zodat het precies werkt zoals u het nodig heeft voor uw project.

*Style int*
- heeft meer dan 170 ingebouwde regels voor moderne CSS-syntaxis en functies
- ondersteunt plug- ins , zodat u uw eigen regels kunt maken
- lost automatisch problemen op waar mogelijk
- is goed getest met meer dan 15000 unit tests
- ondersteunt deelbare configuraties die u kunt uitbreiden of maken
- heeft geen mening , zodat u het kunt aanpassen aan uw exacte behoeften
- een aanvulling op mooie printers zoals Prettier
- heeft een groeiende community en wordt gebruikt door Google, GitHub en WordPress

Ik heb Ejslint gedownload en heb mijn Ejs bestanden gecheckt en had geen errors. Ik kies voor Ejslint omdat ik nog geen ervaring heb met EJS waardoor de error check mij kan helpen. Ook heb ik ESlint gedownload. Door de error check kan het mij helpen wanneer ik mijn opdracht ga inleveren. Ik had de volgende errors tot nu toe (10-5-22) kunnen checken:

![eslint error 1](https://github.com/xiaonanpols21/block-tech-v2/blob/main/public/img-wiki/eslint-error-1.png)

**What formatters did you research and why did you chose a specific formatter to install into your project?**

*Prettier*

Prettier is een eigenwijs code formatter. Het dwingt een consistente stijl af door uw code te parseren en opnieuw af te drukken met zijn eigen regels die rekening houden met de maximale regellengte, en indien nodig code inpakken.
CMD + Shift + P -> Format Document

*Beautify*

VS Code gebruikt intern js-beautify, maar het ontbreekt aan de mogelijkheid om de stijl die u wilt gebruiken aan te passen. Deze extensie maakt het mogelijk om js-beautify in VS-code uit te voeren, EN om elk .js beautifyrc-bestand in de padstructuur van het geopende bestand te respecteren om uw codestijl te laden. Uitvoeren met F1 Beautify (om een selectie te verfraaien) of F1 Beautify-bestand.

Ik heb Prettier gedownload en toegevoegd aan elk bestand op 9-5-22. Ik heb voor Prettier gekozen omdat de meesten mensen Prettier gebruiken. 

**How are your linters and formatters being used? Through NPM run script? With an extension in your code editor?**

Linters gebruik ik met NPM en formatter gebruik ik met een extension via VSC.

**How did you configure the linters and what rules are you using?**

In mijn eslintrc.json heb ik toegevoegd dat hij geen errors moet geven wanneer ik ps5js gebruik. 

# Bronnen

1. https://www.npmjs.com/package/ejs-lint
2. https://eslint-org.translate.goog/?_x_tr_sl=en&_x_tr_tl=nl&_x_tr_hl=nl&_x_tr_pto=wapp
3. https://stylelint.io
4. https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode
5. https://marketplace.visualstudio.com/items?itemName=HookyQR.beautify
