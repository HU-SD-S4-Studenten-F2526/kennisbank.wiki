# End-to-end testing

Tot nu toe hebben we vooral gewerkt met unit tests en (unit-)integratietests. Deze testen draaien geïsoleerd, vaak volledig in memory, zonder dat de volledige applicatie daadwerkelijk hoeft te draaien. Bij end-to-end testing is dat anders.

End-to-end tests testen het systeem zoals een gebruiker het ervaart. Dat betekent dat de applicatie daadwerkelijk draait. De frontend communiceert met de backend, de database wordt aangesproken en de volledige keten wordt doorlopen. We testen dus niet één losse component, maar het gedrag van het systeem als geheel.

Voorbeelden van end-to-end testing zijn:

- API-testing, bijvoorbeeld met tools als RestAssured, IntelliJ HTTP client, Bruno of Postman

- Browserautomatisering, bijvoorbeeld met Selenium of Playwright

In deze workshop werken we met **Playwright**. We combineren Playwright met **Cucumber**, zodat we gedrag kunnen beschrijven in Gherkin-scenario’s. Die scenario’s automatiseren we vervolgens in de browser.

Om onze tests onderhoudbaar te houden, volgen we een architectuurpatroon: het **Page Object Model (POM)**. Daarmee scheiden we testgedrag van UI-details zoals selectors en klik-acties. Net als in productiecode denken we ook in onze testcode na over structuur en verantwoordelijkheid.



Ook end-to-end tests moeten voldoen aan de **FIRST-principes**:

- **Fast** – zo snel mogelijk, ondanks dat ze een volledige applicatie gebruiken

- **Independent** – tests mogen elkaar niet beïnvloeden

- **Repeatable** – altijd hetzelfde resultaat, ongeacht omgeving

- **Self-validating** – geen handmatige controle nodig

- **Timely** – geschreven op het juiste moment

End-to-end tests zijn zwaarder en trager dan unit tests, maar ze geven ons vertrouwen dat het systeem als geheel werkt. Ze vormen daarmee een belangrijke laag in onze kwaliteitsstrategie.



We gaan oefenen met het schrijven voor testen voor ons Lingo project. Beantwoord ook de vragen. Deze behandelen we later klassikaal.

## Testen schrijven voor one Lingo frontend

## Onze setup

We hehbben de playwright cucumber dependency nodig. Doe het volgende in je IntelliJ Terminal.

```bash
cd frontend
npm install --save-dev playwright @cucumber/cucumber
npx playwright install
```

We gaan er vanuit dat je begrijpt wat `cd frontend` en `npm install` doen. Beantwoord de volgende vragen:



**vraag 1:** Waarom gebruiken we de `--save-dev` flag?

**vraag 2:** Wat is/doet `npmx`?



Maar de volgende mappenstructuur aan:

```gcode
frontend/
└── e2e/
    ├── features
    ├── step_definitions
    ├── pages
    └── support
```

Bijvoorbeeld door in je terminal gebruik te maken van het commando `mkdir`.



### Uitleg van de mappenstructuur:

# 📂 `features/`

Hier staan alle `.feature` bestanden in Gherkin.

De bestanden die hier staan zijn leesbaar voor jouw product owner. 

Voorbeeld:

```gherkin
Feature: Login
  Scenario: User logs in
    Given the app is open
    When I login with username "john" password "secret"
    Then I should see "Logged in"
```

📂 `step_definitions/`

Hier staan JavaScript bestanden die de koppeling vormen tussen de feature files en echte code. We noemen dit ook wel de **glue layer**; de lijm tussen voor de business begrijpbare test en testautomatiseringscode.

Dit voorbeeld koppelt de When  stap uit de feature file hierboven aan executeerbare code:

```javascript
When("I login with username {string} password {string}", async function (u, p) {
  await this.auth.login(u, p);
});
```

📂 `pages/`

Hier staan je Page Object Models (POM). Deze laag zorgt ervoor dat je tests onderhoudbaar zijn. 

Dit is de login functie die in het de step_definitions voorbeeld hierboven wordt aangeroepen in `auth.page.js`:

```javascript
async login(username, password) {
  await this.page.locator("#name").fill(username);
  await this.page.locator("#password").fill(password);
  await this.page.locator("button:has-text('Login')").click();
}
```

In `auth.page.js`, maken we voor het eerst gebruik van Playwright functies. We schrijven daar methodes voor alles handelingen die een gebruiker op de pagina kan doen.

Als de login pagina nu van vorm en styling verandert, hoef je nu alleen zijn POM aan te passen en niet de *cucumber features *en *step definitions*. Dit maakt je tests onderhoudbaar.



📂 `support/`

Hier komen we bij de onderste laag. Je vindt hier de technische infrastructuur voor cucumber/playwright. Deze staat in 

- `hooks.js`

- `world.js`

`world.js` is de context van onze testen:

```javascript
class CustomWorld {
  constructor() {
    this.browser = null;
    this.page = null;
  }
}
```

Per scenario houden we dezelfde instantie van de browser en de page vast. Als een nieuw scenario start, maakt cucumber een nieuwe “World”. Dit voorkomt dat scenario's elkaar beïnvloeden.



In `hooks.js` vinden we onze lifecycles:

```javascript
Before(async function () {
  this.browser = await chromium.launch();
  this.page = await this.browser.newPage();
});

After(async function () {
  await this.browser.close();
});
```

Voor elk scenario gebeurt het volgende:

1. De browser start en de browser instantie wordt in onze *world* bewaart: `this.page`

2. We navigeren naar een nieuwe pagina en ook deze word onderdeel van onze *world*

3. Het scenario draait

4. De browser wordt gesloten



### Overzicht in architectuurtermen

Onze End-to-end testen volgen ook een lagen architectuur:

| Map              | Rol              | Vergelijkbaar met           |
| ---------------- | ---------------- | --------------------------- |
| features         | Gedrag           | Requirements / User stories |
| step_definitions | Orchestratie     | Application services        |
| pages            | UI abstractie    | Infrastructure adapter      |
| support          | Technische setup | Framework config            |

**vraag 3:** Welk FIRSST principe wordt gevolgt door het gebruik van de support laag?

**vraag 4**: Welk architectuur principe dat je kent uit S3 zorgt ervoor dat POM pattern de tests onderhoudbaar maakt?



Laten we nu stap voor stap een scenario implementeren.



### Ons eerste scenario schrijven

Installeer eerst cross-env om onze test te laten werken op verschillende operating sysmtems (Windows en Unix based):

`npm install --save-dev cross-env`



#### Stap 1 — Voeg scripts toe in je bestaande `package.json`

```json
{
  "scripts": {
    "test:e2e": "cucumber-js e2e/features --require e2e/step_definitions --require e2e/support",
    "test:e2e:headed": "cross-env HEADLESS=false cucumber-js e2e/features --require e2e/step_definitions --require e2e/support"
  }
}
```

#### Stap 2 — Maak `e2e/playwright.config.js`

**Bestand:** `e2e/playwright.config.js` 

```javascript
export default {
  use: {
    baseURL: process.env.BASE_URL || "http://localhost:5173",
    headless: process.env.HEADLESS !== "false",
    viewport: { width: 1280, height: 720 }
  }
}; 

```

#### Stap 3 — Maak World + Hooks

##### 3.1 `e2e/support/world.js`

```javascript
import { setWorldConstructor } from "@cucumber/cucumber";

class CustomWorld {
  constructor() {
    this.browser = null;
    this.context = null;
    this.page = null;

    this.app = null;
    this.nav = null;
    this.auth = null;
  }
}

setWorldConstructor(CustomWorld);
```

##### 3.2 `e2e/support/hooks.js`

```javascript
import { Before, After } from "@cucumber/cucumber";
import { chromium } from "playwright";
import pwConfig from "../playwright.config.js";

import AppShell from "../pages/app.shell.js";
import NavComponent from "../pages/nav.component.js";
import AuthPage from "../pages/auth.page.js";

Before(async function () {
  this.browser = await chromium.launch({ headless: pwConfig.use.headless });
  this.context = await this.browser.newContext();
  this.page = await this.context.newPage();

  this.app = new AppShell(this.page, pwConfig.use.baseURL);
  this.nav = new NavComponent(this.page);
  this.auth = new AuthPage(this.page);
});

After(async function () {
  await this.browser?.close();
});
```

#### Stap 4 — Maak je minimale Page Objects

##### 4.1 `e2e/pages/app.shell.js`

```javascript
export default class AppShell {
  constructor(page, baseUrl) {
    this.page = page;
    this.baseUrl = baseUrl;
  }

  async open() {
    await this.page.goto(this.baseUrl);
  }
}
```

##### 4.2 `e2e/pages/nav.component.js`

```javascript
export default class NavComponent {
  constructor(page) {
    this.page = page;
  }

  get root() {
    return this.page.locator("nav-bar");
  }

  async goLogin() {
    await this.root.locator("text=Login").click();
  }
}
```

##### 4.3 `e2e/pages/auth.page.js`

```javascript
export default class AuthPage {
  constructor(page) {
    this.page = page;
  }

  get currentUser() {
    return this.page.locator("s3-currentuser");
  }

  async login(username, password) {
    await this.currentUser.locator("input#name").fill(username);
    await this.currentUser.locator("input#password").fill(password);
    await this.currentUser.locator("button:has-text('Login')").click();
  }

  async expectLoggedInAs(username) {
    await this.currentUser
      .locator(`text=Logged in as ${username}.`)
      .waitFor();
  }
}
```

#### Stap 5 — Maak je eerste feature file (Gherkin)

**Bestand:** `e2e/features/login.feature`

```gherkin
Feature: Login

  Scenario: User can login
    Given the app is open
    When I navigate to login
    And I login with username "admin" password "admin"
    Then I should be logged in as "admin"
```

#### Stap 6 — Maak step definitions voor login

**Bestand:** `e2e/step_definitions/login.steps.js`

```javascript
import { Given, When, Then } from "@cucumber/cucumber";

Given("the app is open", async function () {
  await this.app.open();
});

When("I navigate to login", async function () {
  await this.nav.goLogin();
});

When(
  "I login with username {string} password {string}",
  async function (username, password) {
    await this.auth.login(username, password);
  }
);

Then("I should be logged in as {string}", async function (username) {
  await this.auth.expectLoggedInAs(username);
});
```

Draai de testen. Probeer eerst: `npm run test:e2e:headed` en dan `npm run test:e2e`.



**vraag 5:** Wat is het verschil tussen `npm run test:e2e:headed` en `npm run test:e2e`?

**vraag 6:** Waar staan deze geconfigureerd?





### Zelf een feature implementeren

We gaan nu de register flow test-automatiseren.

Bekijk voordat je dit doet `frontend/src/services/login-service.js`.

We hebben een shortcut genomen. De login is nep en gebruikt de localstorage. Dit betekent dat jouw geregistreede user niet blijft bestaan tussen twee Cucumber scenario's.



**vraag 7:** Wat is localstorage en waarom onthoudt de app een geregistreerde user niet tussen twee Cucumber scenario's? 



#### Stap 1 Je krijgt een feature file:

`e2e/features/register.feature`

```gherkin
Feature: Register

  Scenario: A user can register
    Given the app is open
    When I navigate to login
    And I open the register form
    And I register with username "e2e_user" firstname "E2E" lastname "Student" password "secret"
    Then I should be logged in as "e2e_user"
```

#### Stap 2 Je krijgt step definitions met “TODO’s”

`e2e/step_definitions/register.steps.js`

```javascript
import { When } from "@cucumber/cucumber";

When("I open the register form", async function () {
  // TODO: bedenk: welke pagina? welke actie?
});

When(
  "I register with username {string} firstname {string} lastname {string} password {string}",
  async function (username, firstname, lastname, password) {
    // TODO: bedenk: waar zit het formulier? welke velden? welke knop?
  }
);
```



#### Je gaat nu die TODO’s invullen.

Hoe pak je dit aan? (methode)

Denk per stap: **pagina + handeling**

Elke Gherkin step beschrijft gedrag, maar jij moet vertalen naar:

1. **Waar ben ik in de UI?** (welke pagina / component)

2. **Wat moet ik doen?** (klik, invullen, submit)

3. **Hoe vind ik het element?** (selector)

4. **Welke Playwright actie hoort daarbij?** (`click`, `fill`, `expect`, etc.)

5. **Waar hoort dit in de code?**
   
   - UI details/selector → **Page Object**
   
   - Orchestratie (de flow) → **Step definition**

Stap-voor-stap: Register flow implementeren



#### Stap A — Ga handmatig naar de eerste stap in de UI

1) Start de frontend
- `npm run dev`

- Open de app in je browser.

2) Volg de user journey (handmatig)

De feature zegt:

1. app open

2. navigate to login

3. open register form

4. invullen + registeren

Doe dit nu zelf:

- Klik in de app op **Login**

- Kijk wat je ziet

- Klik op **Register** (om het register formulier te openen)

**Vraag die je steeds stelt:**

> “Welke pagina of component en welke UI actie hoort bij deze Gherkin step?”



Open de devtools:

- Windows/Linux: `Ctrl + Shift + I`

- Mac: `Cmd + Opt + I`

En gebruik de inspector om een beeld te krijgen van de pagina structuur.



Stap A "I navigate to login" is al geimplementeerd.

Als je de inspector gebruikt, dan zie je dat de navigatie naar login gebeurt via `nav-bar`.

In onze login stepst gebruiken we daarom het "nav" POM:

```javascript
When("I navigate to login", async function () {
    await this.nav.goLogin();
});
```

De methode "goLogin" beschrijft de gebruikers handeling.



#### Stap B — Welke Page Object hoort erbij?

“I open the register form”



Waar is de knop?

Als je met je devtools je pagina inspecteert zie je het volgende:

```html
<s3-currentuser><template shadowrootmode="open"><!---->
      <!--?lit$360794998$--><span class="error"><!--?lit$360794998$--></span>
      <s3-login username=""><template shadowrootmode="open"><!---->
        <form>
          <div>
            <div>
              <label for="name">Username:</label>
              <input type="text" id="name" name="user_name">
            </div>
            <div>
              <label for="password">Password:</label>
              <input type="password" id="password" name="user_password">
            </div>
          </div>
          <div>
            <button type="button">Login</button>
            <button type="button">
              Register
            </button>
          </div>
        </form>
      </template></s3-login>
    </template></s3-currentuser>
```

- Hij staat (in jouw app) bij `s3-currentuser` (daar zit login én register toegang).

- We hebben deze pagina in onze POM's de "Authpage" genoemd.

- We concluderen dus dat Step “open register form” hoort bij `AuthPage`

De authpage pom in `auth.page.js`, heeft al de login methode.

We gaan hier een "register" methode aan toevoegen.



#### Stap C — Gebruik DevTools inspector voor selectors

Klik met je devtools inspector op het element dat je nodig hebt.

Klik op de "register" knop. We hebben informatie hierover nodig om de register methode te implementeren.

Je ziet nu HTML zoals:

- tagnaam (bijv. `button`)

- id (`#username`)

- classes (`.accept`)

- tekst (innerText)

**Je doel:**  
een selector vinden die:

- stabiel is (niet afhankelijk van layout)

- begrijpelijk is

- liefst uniek is



#### Stap D — Playwright basics: hoe commando’s werken

Playwright werkt met drie kernideeën:

##### 1) Locator

Een “zoekopdracht” naar een element op de pagina.

```javascript
const button = this.page.locator("button:has-text('Register')");
```

##### 2) Actie

Wat je doet met dat element:

- klikken:

```javascript
await button.click();
```

- tekst invullen:

```javascript
await this.page.locator("input#username").fill("e2e_user");
```

##### 3) Wachten / checken (assertions)

```javascript
await this.page.locator("text=Logged in as e2e_user.").waitFor();
```

Belangrijk: Playwright commando’s zijn bijna altijd `async`, dus je gebruikt `await`.



Je kunt in de documentatie van Playwright een overzicht vinden van beschikbare acties, locators en assertions:

https://playwright.dev/docs/input

https://playwright.dev/docs/test-assertions



#### Stap E — Bouw de POM actie eerst, dan pas de step

##### 1) Voeg functies toe aan `AuthPage`

Open: `e2e/pages/auth.page.js`

Voeg deze methodes toe (studenten maken dit):

```javascript
async openRegisterForm() {
  // TODO: kies locator voor de register knop
}

async register({ username, firstname, lastname, password }) {
  // TODO: fill velden + klik register
}
```

##### 2) Maak de selectors met DevTools info

Je gaat op zoek naar velden:

- `#username`

- `#firstname`

- `#lastname`

- `#password`

- knop “Register”

Vervolgens schrijf je Playwright acties:

```javascript
await this.currentUser.locator("input#username").fill(username);
```

##### 3) Koppel POM methodes in de step definition

Dan pas vul je de TODO in:

```javascript
When("I open the register form", async function () {
  await this.auth.openRegisterForm();
});
```

```javascript
When(
  "I register with username {string} firstname {string} lastname {string} password {string}",
  async function (username, firstname, lastname, password) {
    await this.auth.register({ username, firstname, lastname, password });
  }
);
```

#### Checklist: zo werk je per step

Voor elke Gherkin step:

✅ 1. Doe het handmatig in de UI  
✅ 2. Bepaal: welke pagina/component is verantwoordelijk?  
✅ 3. Zoek element met inspector  
✅ 4. Bedenk selector (stabiel)  
✅ 5. Voeg methode toe in Page Object  
✅ 6. Roep methode aan in step definition  
✅ 7. Run test → fix selectors → run opnieuw



#### Extra tips:

##### Kies selectors slim

Voorkeur:

1. `data-testid` (als die bestaat)

2. `id`

3. tekst (`text=Register`)

4. CSS combinaties (`s3-currentuser button:has-text('Register')`)

Vermijd:

- nth-child selectors

- lange css chains

- classes die UI styling zijn



##### Debug met headed mode

`npm run test:e2e:headed`

Dan zie je de browser en kun je “meekijken”.



#### Opdracht

1. Implementeer in `AuthPage`:
   
   - `openRegisterForm()`
   
   - `register(...)`

2. Implementeer de TODO’s in `register.steps.js` door de `AuthPage` methodes aan te roepen.

3. Zorg dat de feature `register.feature` groen wordt.



## Testcode genereren – handig hulpmiddel, maar denk kritisch

Wanneer je begint met end-to-end testen kan het schrijven van Playwright-code nog wat onwennig voelen. Gelukkig biedt Playwright een handige functie: je kunt testcode automatisch laten genereren met de *codegen*-tool. Terwijl jij in de browser klikt, typt en navigeert, genereert Playwright de bijbehorende teststappen.

Dat is een krachtig hulpmiddel. Het helpt je om snel te zien welke Playwright-commando’s horen bij een bepaalde actie en welke selectors automatisch worden gekozen. Zeker in het begin is het een goede manier om de syntaxis en mogelijkheden van Playwright te leren kennen.

Maar – en dit is belangrijk – gegenereerde code is nooit het eindproduct.

De gegenereerde test is een startpunt, geen eindoplossing. Playwright kiest vaak zeer specifieke selectors of lange CSS-structuren die werken op dat moment, maar kwetsbaar zijn voor kleine wijzigingen in de UI. Als je die code klakkeloos overneemt, krijg je fragiele tests die snel breken en lastig te onderhouden zijn.

Daarom volgen we een aantal best practices.

Een goede end-to-end test test het gedrag van de applicatie zoals een gebruiker die ervaart. Dat betekent dat je elementen selecteert op basis van rol, naam, label of zichtbare tekst – niet op basis van styling of complexe DOM-structuren. Selectors moeten betekenisvol en stabiel zijn. Denk bijvoorbeeld aan het gebruik van toegankelijke rollen of expliciete `data-testid` attributen als dat nodig is. Je test wat de gebruiker ziet en gebruikt, niet hoe de HTML toevallig is opgebouwd.

Daarnaast moet elke test onafhankelijk zijn. Tests mogen geen gedeelde toestand hebben en mogen elkaar niet beïnvloeden. Playwright helpt hierbij door iedere test in een schone browsercontext te draaien, maar je moet zelf ook nadenken over testdata. Een test die alleen werkt omdat een vorige test al een gebruiker heeft aangemaakt, is geen goede test.

Verder moeten tests duidelijk en intentioneel zijn. De lezer moet begrijpen wat er getest wordt, zonder zich door technische details heen te worstelen. Daarom gebruiken we het Page Object Model: UI-details en selectors zitten in de page objects, terwijl scenario’s in Cucumber leesbaar en gedragsgericht blijven.

Ook assertions verdienen aandacht. Een goede test controleert expliciet het verwachte gedrag. Vertrouw niet op het feit dat er geen foutmelding verschijnt; controleer wat er wél moet gebeuren. Playwright wacht automatisch op veel interacties, dus vermijd onnodige timeouts of handmatige waits. Vertrouw op de ingebouwde wachttijdmechanismen in plaats van `setTimeout`-achtige constructies.

Tot slot: houd tests klein en gefocust. Een end-to-end test hoeft niet het hele systeem in één scenario te bewijzen. Test één gebruikersdoel per scenario. Dat maakt falende tests beter te begrijpen en eenvoudiger te onderhouden.

Kort gezegd: gebruik testcode-generatie als leerhulpmiddel en versneller, maar herschrijf en structureer de code volgens goede ontwerpprincipes. Ook testcode is software – en moet dus net zo zorgvuldig ontworpen worden als productiecode.

#### Cross-browser testen

Een belangrijk voordeel van Playwright is dat we niet gebonden zijn aan één browser. Met dezelfde tests kunnen we onze applicatie draaien in **Chromium (Chrome/Edge), Firefox en WebKit (Safari-engine)**.

Dat betekent dat we met één testcodebase kunnen controleren of onze applicatie zich consistent gedraagt in verschillende browserengines.

Dit is belangrijk omdat browsers onderling subtiele verschillen kunnen hebben in:

- rendering

- event handling

- JavaScript uitvoering

- CSS ondersteuning

Door cross-browser testing op te nemen in onze CI-pipeline verhogen we het vertrouwen dat onze applicatie voor alle gebruikers correct werkt, ongeacht hun browserkeuze.

Cross-browser testen maakt onze E2E-laag dus niet alleen functioneel waardevol, maar ook strategisch belangrijk voor kwaliteit.



#### Volg best practices

We hebben je hiermee een samenvatting van de Playwright best practices gegven. **Check bij ieder framework dat je gebruikt de best practices.** Die van Playwright vind je hier:

https://playwright.dev/docs/best-practices

Hier vind je de Playwright documentatie over codegen:

https://playwright.dev/docs/codegen-intro



### Vragen:

**vraag 8:**  
Playwright adviseert om tests klein en gefocust te houden en gebruik te maken van ingebouwde wachttijden in plaats van handmatige timeouts.  
Welke FIRST-principes worden hiermee ondersteund en waarom?

---

**vraag 9:**  
Waarom zijn stabiele selectors (zoals role, label of data-testid) belangrijk voor het FIRST-principe *Repeatable*?

---

**vraag 10:**  
Waarom moeten E2E-tests elkaar niet beïnvloeden?  
Welk FIRST-principe wordt hier direct geraakt?

---

**vraag 11:**  
Een test controleert niet expliciet of een gebruiker is ingelogd, maar gaat er impliciet van uit dat het goed is gegaan omdat er geen foutmelding verschijnt.  
Welk FIRST-principe wordt hier geschonden? Leg uit.

---

**vraag 12:**  
Waarom is het Page Object Model een manier om de onderhoudbaarheid van je tests te verhogen?  
Met welk kwaliteitsattribuut uit ISO25010 kun je dit verbinden?

---

### 🔹 E2E-tests in de pipeline

**vraag 13:**  
Op welk moment in een CI-pipeline zouden E2E-tests moeten draaien?  
Leg uit waarom je ze niet als eerste stap uitvoert.

---

**vraag 14:**  
Wat zijn de voor- en nadelen van het draaien van E2E-tests bij elke push naar een feature branch?

---

**vraag 15:**  
Wat is een flaky test en waarom zijn flaky tests gevaarlijk in een CI-omgeving?

---

**vraag 16:**  
Stel dat jullie E2E-tests 15 minuten duren.  
Wat betekent dit voor jullie ontwikkelsnelheid en Definition of Done?

---

**vraag 17:**  
Waarom is het meestal geen goed idee om 100% van je testdekking via E2E-tests te willen behalen?

---

**vraag 18:**  
Waarom is cross-browser testing waardevol in een CI-pipeline?  
Wanneer zou je ervoor kiezen om niet alle browsers bij elke push te testen?
