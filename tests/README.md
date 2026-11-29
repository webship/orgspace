# Organization Space tests

The behaviour tests of Organization Space: Gherkin features run by
[webship-js](https://www.npmjs.com/package/webship-js) (Playwright and Cucumber)
with the Drupal steps of
[@webship-js/drupal-core-steps](https://www.npmjs.com/package/@webship-js/drupal-core-steps)
and [@webship-js/drupal-cms-steps](https://www.npmjs.com/package/@webship-js/drupal-cms-steps).
`cucumber.js` in the project root holds the configuration.

| Folder | What it holds |
| --- | --- |
| `features/` | the features (3 files, 4 scenarios) |
| `step-definitions/` | this project's own steps: the chat panel of the space |
| `recipes/orgspace_test/` | the test fixtures: the Echo test model of Drupal AI as the chat model |
| `reports/`, `screenshots/`, `videos/` | what a run writes (not committed) |

## From nothing to a green run

### 1. A Drupal CMS site with Organization Space, in DDEV

```bash
mkdir orgspace-site && cd orgspace-site
ddev config --project-type=drupal --docroot=web
ddev start
ddev composer create-project drupal/cms
ddev composer config minimum-stability dev
ddev composer require drupal/orgspace:1.0.x-dev
ddev drush site:install drupal_cms_installer installer_site_template_form.add_ons=orgspace --account-name=webmaster -y
```

### 2. The test accounts

The suite logs in as the accounts that `cucumber.js` lists in
`worldParameters.users`, and never creates or deletes an account: the site
build does. One a role of the space, the webmaster, and an account without a
role. Choose the passwords and keep them in your environment only:

```bash
export WEBMASTER_PASS='…' AUTHENTICATED_USER_PASS='…' COORDINATOR_PASS='…' MEMBER_PASS='…'
ddev drush user:password webmaster "$WEBMASTER_PASS"
ddev drush user:create authenticated_user --mail=authenticated_user@example.test --password="$AUTHENTICATED_USER_PASS"
ddev drush user:create coordinator --mail=coordinator@example.test --password="$COORDINATOR_PASS" && ddev drush user:role:add coordinator coordinator
ddev drush user:create member --mail=member@example.test --password="$MEMBER_PASS" && ddev drush user:role:add member member
```

Then the test fixtures, so the chat answers without a real AI model (the Echo
provider is in Drupal AI's test modules: set
`$settings['extension_discovery_scan_tests'] = TRUE;` in `settings.php`):

```bash
ddev drush recipe ../recipes/orgspace/tests/recipes/orgspace_test -y
```

### 3. Run the suite

With Node.js 24 and Yarn 4 (through Corepack):

```bash
corepack enable
yarn install
npx playwright install chromium
LAUNCH_URL=https://orgspace-site.ddev.site yarn test
```

CI does the same on a fresh Drupal CMS: see `functional-testing (Drupal CMS)`
in `.gitlab-ci.yml`.
