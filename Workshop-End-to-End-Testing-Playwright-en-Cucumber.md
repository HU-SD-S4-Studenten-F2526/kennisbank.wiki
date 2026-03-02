# End-to-end testing

- Anders dan met onze unit- en unit-integration testen, heeft end-to-end testing een draaiende applicatie nodig.

- Voorbeelden van end-to-end testing
  
  - API testen met RestAssured, IntelliJ http, Bruno of Postman
  
  - Browserautomatisering met Selenium of Playwright



Wij gaan werken met Playwright. We automatiseren cucumber scenario's en maken onze testen onderhoudbaar door een design pattern te volgen het Page Object Model pattern.



Laten we eerst een test gaan maken voor Lingo



Doe het volgende in je IntelliJ Terminal.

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



Wat gebeurt er in deze mappen?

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



Overzicht in architectuurtermen

Onze End-to-end testen volgen ook een lagen architectuur:

| Map              | Rol              | Vergelijkbaar met           |
| ---------------- | ---------------- | --------------------------- |
| features         | Gedrag           | Requirements / User stories |
| step_definitions | Orchestratie     | Application services        |
| pages            | UI abstractie    | Infrastructure adapter      |
| support          | Technische setup | Framework config            |

**vraag 3:** Welk FIRSST principe wordt gevolgt door het gebruik van de support laag?

**vraag 4**: Welk architectuur principe dat je kent uit S3 zorgt ervoor dat POM pattern de tests onderhoudbaar maakt?



Laten we nu stap voor stap een scenario implementeren

Installeer eerste cross-env om onze test te laten werken op verschillende operating sysmtems (Windows en Unix based):

`npm install --save-dev cross-env`



Stap 1 — Voeg scripts toe in je bestaande `package.json`

```json
{
  "scripts": {
    "test:e2e": "cucumber-js e2e/features --require e2e/step_definitions --require e2e/support",
    "test:e2e:headed": "cross-env HEADLESS=false cucumber-js e2e/features --require e2e/step_definitions --require e2e/support"
  }
}
```

Stap 2 — Maak `e2e/playwright.config.js`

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

Stap 3 — Maak World + Hooks

3.1 `e2e/support/world.js`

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

3.2 `e2e/support/hooks.js`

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

Stap 4 — Maak je minimale Page Objects

4.1 `e2e/pages/app.shell.js`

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

4.2 `e2e/pages/nav.component.js`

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

4.3 `e2e/pages/auth.page.js`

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

Stap 5 — Maak je eerste feature file (Gherkin)

**Bestand:** `e2e/features/login.feature`

```gherkin
Feature: Login

  Scenario: User can login
    Given the app is open
    When I navigate to login
    And I login with username "admin" password "admin"
    Then I should be logged in as "admin"
```

Stap 6 — Maak step definitions voor login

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

**vraag 7:** Waarom slaagt de test niet?






