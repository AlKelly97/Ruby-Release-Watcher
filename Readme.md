# Release Watcher

A small Sinatra app for tracking projects and checking their latest releases, with a current focus on GitHub repositories.

## What it does

- Add projects you want to track.
- Store a project name, source, and URL.
- Refresh a single GitHub project to fetch its latest release.
- Refresh all GitHub projects in one go.
- Show the latest release tag, release URL, publish date, and last checked time.
- Display success and error flash messages for common actions.

## Current sources

- GitHub
- Steam (placeholder for future support)
- Website (basic tracking only)

At the moment, release fetching is implemented for GitHub repositories.

## Tech stack

- Ruby
- Sinatra
- Sequel
- SQLite
- ERB templates with partials
- MiniTest and Rack::Test for automated tests
- GitHub Actions for CI

## Project structure

```text
.
├── app.rb
├── config.ru
├── db/
│   ├── setup.rb
│   └── migrate_*.rb
├── public/
│   └── app.css
├── views/
│   ├── layout.erb
│   ├── index.erb
│   ├── _flash.erb
│   ├── _project_form.erb
│   └── _project_row.erb
├── test/
│   ├── test_helper.rb
│   └── app_test.rb
└── .github/
    └── workflows/
        └── ci.yml
```

## How it works

When a project is added with `source = github`, the app parses the GitHub repository URL and stores the owner and repository name. On refresh, it calls the GitHub API for the latest release and saves the returned metadata to the database.

Non-GitHub projects can still be stored, but GitHub release refresh is only supported for valid GitHub repositories.

## Getting started

### 1. Install dependencies

```bash
bundle install
```

### 2. Set up the database

```bash
ruby db/setup.rb
```

If migrations are used separately in this project, run those as well.

### 3. Start the app

```bash
bundle exec rackup
```

Then open the local URL shown in the terminal, usually:

```text
http://localhost:9292
```

## Running tests

Run the test suite with:

```bash
bundle exec rake test
```

Tests use the test environment and should run against a separate SQLite test database.

## CI

GitHub Actions is set up to run the test suite automatically on pull requests and pushes to the main branch configuration used by the repository.

## Known limitations

- Release fetching is currently GitHub-only.
- Steam and website sources are not yet fully implemented.
- Rate limiting and some API edge cases are still being expanded.
- UI is intentionally simple and focused on clarity.

## Future ideas

- Mock/stub GitHub API calls in tests.
- Improve release status display and filtering.
- Add more source integrations.
- Deploy the app.
- Add stronger production configuration and logging.

## Learning goals

This project has been built in a lab-style, step-by-step way to practice:

- Sinatra routing and views
- ERB partials and page structure
- SQLite and Sequel data handling
- form handling and validation
- automated testing with MiniTest
- CI with GitHub Actions
- iterative UI improvement