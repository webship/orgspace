# Organization Space

A private home on the web for an organization: its members and committees, programmes and projects, events and documents, and the Organization guide, an avatar that welcomes members and volunteers.

A Drupal CMS site template of the Avatar Space family: Family, School,
University, Company, Organization, Club, Clinic, Dev and Test Space.

## What it gives you

- **News**, **events** (when, where, organized by), **programmes and projects** (status, dates, committee), **committees** (chair), **members** (role, committees) and **documents** (minutes, reports, policies, guides, files).
- **Focus areas** (a vocabulary) for projects, events and news: Education, Environment, Health, Community, Culture, Youth.
- **Pages** (the Webpage content type) for anything else the space wants to say, built with Display Builder, and a contact form.
- Tabs: **Dashboard** (the front page), **News**, **Events**, **Projects**, **Committees**, **Members**, **Documents**.
- **Example content** to start from: three committees, five members, three projects, four events, three documents and three news items. Edit them, or delete them and add your own.
- The Organization guide's chat, docked on the left: things to ask first ("What events are coming up?"), the focus areas as topics, quick replies, and a menu to start a new chat or show the panel wide, floating or hidden. They are the chat block's *Conversation* settings.

## Roles

- **Coordinator**: everything, and reviews the guide's notes.
- **Member**: sees the organization's pages and talks to the Organization guide.

## Dashboards

Each role has its dashboard, built with [Web Dashboard](https://www.drupal.org/project/webdashboard), [Webpage](https://www.drupal.org/project/webpage)
and Display Builder. The front page is the dashboard of the person who is logged in, and people land on
it after they log in. Each list shows the most pressing items first, with a date, a person or a status, and a link to all of them. Change a dashboard in *Structure > Web Dashboards*.

Every dashboard opens with the space at a glance, the *Space cards* of
[Avatar Space](https://www.drupal.org/project/avatar_space): a card for each
part of the space, with its icon, what it is for and how many of them the
person may see, which opens the list.

- **Administrator**: The space at a glance, what they may add, a welcome card, Quick tasks.
- **Content editor**: The space at a glance, a welcome card, what they may add.
- **Coordinator**: Coming events, News, Projects, a welcome card, what they may add.
- **Member**: Coming events, News, a welcome card, Documents.

## Privacy

The space is private: people who are not signed in are asked to sign in. Everyone logs in to use the space, its
avatar and its AI: the chat is shown only to people who are logged in.

## Install

With the Drupal CMS installer: choose **Organization Space** among the site templates.
Or with Drush, on a Drupal CMS codebase. Until its modules have stable releases, the
template comes from its development release, and Drupal CMS takes development
releases (`prefer-stable` keeps the rest stable):

```bash
composer config minimum-stability dev
composer require drupal/orgspace:1.0.x-dev
drush site:install drupal_cms_installer installer_site_template_form.add_ons=orgspace
```

The site opens in Gin, front and back, in the organization's colors and logo, with
the toolbar at the top and the Organization guide's chat docked on the left of every
page (on a phone, in the page).

## The Organization guide

The Organization guide is the face, voice and eyes of the Drupal AI chatbot (DeepChat
with the Avatar chat processor of [AI Avatar](https://www.drupal.org/project/ai_avatar)).
Its mind is the site's default Drupal AI chat model: choose a provider and a
model in *Configuration » AI » AI Settings* (or pick one on the avatar's page
at *Structure » Avatars*). It explains how things work, points people to the right document or person, and invites them to take part.

- It speaks its answers with a browser voice, listens when the person holds
  the microphone button, and can see through a camera only when the person
  turns it on and presses *Look*; nothing is recorded.
- It can fly over the page and point at a menu link or a heading it talks
  about.
- It keeps short notes about the people it knows; they wait for review at
  *Content » Avatar memories* before it uses them, and they expire.

## Demo content

The template comes with a small organization to try it with: five committees, members, volunteers and staff, events, projects, documents and news.

Test users, with no password: log in as one with `drush uli NAME`, or set a
password first. Delete them, or block them, before the site goes live.

- Members: `amal.haddad`, `ben.cohen`, `diego.ramos`, `erik.larsen`, `fatima.noor`, `hiro.sato`, `nina.petrova`, `zara.ali`
- Coordinators: `george.miller`, `grace.okafor`, `isabel.costa`, `salma.yusuf`, `thomas.muller`

## AI providers

The guide's chat needs one chat provider of Drupal AI. The template brings
these with Composer, and installs none of them, so pick one under
*Extend* (or `drush en <module>`), add its key under *Configuration > System >
Keys*, and choose its models under *Configuration > AI > AI Default Settings*:

- amazee.io (`ai_provider_amazeeio`), the Drupal CMS default
- Anthropic (`ai_provider_anthropic`)
- OpenAI (`ai_provider_openai`)
- Google Gemini (`gemini_provider`)
- Grok from xAI (`grok`)
- A command line tool on the server, such as Claude Code, Codex or Gemini CLI
  (`ai_provider_cli`), for a local or private site

## The guide's voice

The guide speaks with the ElevenLabs voice "Rajab Natshah - Tech Explainer"
(`elevenlabs`, a text to speech provider of Drupal AI), and moves its mouth
with it. Its key is the Key module's `elevenlabs` key, read from the
`ELEVENLABS_API_KEY` environment variable, so no key is kept in configuration;
it must be a key of the ElevenLabs account the voice belongs to. Without a
key, or when ElevenLabs fails, the guide speaks with the browser's voice.
Change the voice, or turn it off, under *Drupal AI voice* on the avatar's
settings.

## Requirements

Drupal CMS 2 (Drupal 11.4 or 12), [Drupal AI](https://www.drupal.org/project/ai),
[Avatar](https://www.drupal.org/project/avatar), [AI Avatar](https://www.drupal.org/project/ai_avatar),
[Avatar Space](https://www.drupal.org/project/avatar_space), [Web Dashboard](https://www.drupal.org/project/webdashboard)
and [Display Builder](https://www.drupal.org/project/display_builder).

## Tests

The webship-js suite in `tests/` checks that people log in to use the space,
that each role lands on its dashboard, and that the chat answers (with the Echo
test model of Drupal AI, from `tests/recipes/orgspace_test`). The CI pipeline builds
a fresh Drupal CMS with this template and runs it; to run it on a local site,
create an account for each role, set their passwords in the environment (see
`cucumber.js`), then:

```bash
yarn install
LAUNCH_URL=https://example.ddev.site yarn test
```
