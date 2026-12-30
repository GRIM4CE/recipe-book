# Recipe Book

A shared recipe app in English and French. Give it a link, a screenshot or a
photo of a handwritten note, and the Claude API turns it into a structured
recipe that can be searched, scaled and translated.

**Live at [recipes.jonleibham.com](https://recipes.jonleibham.com/).** Anyone
can browse. Adding and editing is by invitation.

My recipes were scattered across Google Docs, emails, texts, websites and
handwritten notes. I wanted them in one place I could share, with a few
invited people adding their own. It had to work in English and French, because
family members read in both. I also wanted to strengthen my React skills. Three
people use it, me included.

<p>
  <img src="docs/screenshots/list-desktop.png" width="74%" alt="The recipe list on a desktop: a search box, category filters, and two columns of overlapping cards colored by category, each showing a recipe's title and first ingredients.">
  <img src="docs/screenshots/list-phone.png" width="21.4%" alt="The same list on a phone: one column of overlapping cards, each showing a recipe's title and first ingredient.">
</p>

I designed and built it, using Claude. The look is inspired by
[Highball](https://www.studioneat.com/blogs/main/17985764-introducing-highball).
The screenshots show sample recipes.

## What it does

- **Imports recipes.** Paste a link or text, or pick one or more photos. Claude
  returns the title, servings, ingredients, steps, category, credit and
  language. The result fills in the form for a person to check, and nothing is
  saved until they do. If a page holds several recipes, you choose one.
- **Translates on demand.** Pick the other language on a recipe and Claude
  translates it. The translation is stored beside the original, and marked out
  of date if the original changes. Going into French, cups and Fahrenheit
  become grams, millilitres and Celsius.
- **Finds things.** Search allows for typos, missing accents and synonyms
  ("whisky" finds bourbon), and covers both languages of a translated recipe.
- **Scales ingredients.** Doubling 4 tbsp gives 1/2 cup, not 8 tbsp.
- **Installs on a phone** from the browser, with the interface in English or
  French.

<p>
  <img src="docs/screenshots/import-desktop.png" width="74%" alt="The new recipe form on a desktop: a panel at the top imports from a URL, pasted text or photos, above empty fields for title, summary, servings, language and category.">
  <img src="docs/screenshots/recipe-phone.png" width="21.4%" alt="A bolognese recipe on a phone: tags, a one-line summary, buttons to halve or double the quantities, the ingredients and the numbered steps.">
</p>

## How it works

| Part | Built with |
| --- | --- |
| Web app | React 19 and Vite, plain CSS, on AWS Amplify Hosting |
| API | Express 5 in TypeScript, on AWS Lambda |
| Data | Turso (hosted SQLite); a local file in development |
| Photos | S3, uploaded straight from the browser |
| Sign-in | Amazon Cognito, with a code sent by email |
| Import and translation | Claude Haiku 5.5, held to a fixed JSON schema |

For a link, Claude fetches the page itself, limited to that page's site. The
API gives each import 50 seconds, then stops and says why it failed. Reading is
public. Changes need an invited person's sign-in, or the secret key of the
separate import API that automation can use.

More detail:

- [Design specs](docs/superpowers/specs/), kept as first written, so some
  details have changed since
- [Decision records](docs/adr/)
- [Deploy runbook](docs/deploy.md)

## Run it

You need Node 22 or later. You don't need an AWS account or Docker.

```sh
npm install && npm install --prefix web
cp .env.example .env
npm run seed   # sample recipes, in data/recipe-book.db
npm run all    # API on :4181, web app on :5173
```

Open <http://localhost:5173>. Any name signs you in locally. Import and
translation need an `ANTHROPIC_API_KEY` in `.env`, and inviting people needs
Cognito. The rest works without either.

## How it's tested

```sh
npm run typecheck
npm test                       # API, against a temporary database
npm test --prefix web          # search, scaling, sign-in and translated text
npm run build --prefix web
```

GitHub Actions runs all four on every pull request. The tests use a stand-in
for Claude, so they check how the app handles its answers, not how good those
answers are.
