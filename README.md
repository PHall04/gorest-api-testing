# GoREST API Testing

Automated API tests for the [GoREST v3 API](https://gorest.co.in), written in
Java with Cucumber and REST Assured.

You can run the tests in two ways:

- [In an IDE](#option-1-run-in-an-ide), using Java and Maven on your machine
- [Through Docker](#option-2-run-through-docker), with nothing installed except
  Docker

## 1. Clone the repository

PowerShell or Git Bash:

```bash
git clone https://github.com/PHall04/gorest-api-testing.git
cd gorest-api-testing
```

## 2. Add your token

Create a GoREST access token with the `users:read` and `users:write` scopes on
your GoREST account. Then create a file called `.env` in the project root
containing the line below. This is file content, not a command:

```text
GOREST_TOKEN=your-token
```

- Do NOT put quotes around the token.
- `.env` is ignored by Git and should never be committed.

Both options below read the token from this file.

## Option 1: Run in an IDE

**You will need:** Java 21 or newer, and an IDE with Maven support. The steps
below are for IntelliJ IDEA.

1. Open the project folder in IntelliJ. It will import the Maven project
   automatically.
2. Check the project uses Java 21 or newer under
   **File → Project Structure → Project → SDK**.
3. Right-click `src/test/java/com/phall04/gorest/RunCucumberTests.java` and
   select **Run**.

This runs every scenario, including known defects, which are expected to fail.
To skip them:

1. Open **Run → Edit Configurations** and select `RunCucumberTests`.
2. Add this to **VM options**. This goes in IntelliJ, not a terminal:

   ```text
   -Dcucumber.filter.tags="not @known-defect"
   ```

3. Run it again.

The token is read from `.env` automatically. If you prefer, you can instead
set `GOREST_TOKEN` under **Environment variables** in the same run
configuration.

To run a single feature or scenario, use the run icon next to it in the
`.feature` file. These icons may need the **Cucumber for Java** plugin, which
you can install from **Settings → Plugins → Marketplace**.

**Reports:** `target/cucumber-report.html`

## Option 2: Run through Docker

**You will need:** [Docker Desktop](https://www.docker.com/products/docker-desktop/),
open and running.

### Build the image

PowerShell or Git Bash:

```bash
docker build -t gorest-tests .
```

Rebuild after any change to the tests or `pom.xml`.

### Run the tests

Use the command for your shell, as they are NOT interchangeable. If you are not
sure which you are in, a PowerShell prompt starts with `PS`.

PowerShell only:

```powershell
docker run --rm --env-file .env -v "${PWD}/reports:/reports" gorest-tests
```

Git Bash only:

```bash
MSYS_NO_PATHCONV=1 docker run --rm --env-file .env -v "$(pwd -W)/reports:/reports" gorest-tests
```

macOS or Linux terminal only:

```bash
docker run --rm --env-file .env -v "$(pwd)/reports:/reports" gorest-tests
```

This runs every scenario except known defects. To change which tests run, add
`-e TAGS="..."` before `gorest-tests`, i.e. `-e TAGS="@smoke"`. This works the
same in every shell.

**Reports:** `reports/cucumber-report.html`

To remove the image when you are done (PowerShell or Git Bash):

```bash
docker rmi gorest-tests
```

## Tags

| Tag | Meaning |
|---|---|
| `@smoke` | A small set of quick checks |
| `@known-defect` | Fails because the GoREST API does not match its documentation. Expected to fail |

## Troubleshooting

| Problem | Fix |
|---|---|
| `GOREST_TOKEN is not set` | Check `.env` is in the project root and contains `GOREST_TOKEN=...` |
| Failures ending `but was <401>` | Your token has expired. Create a new one and update `.env` |
| Failures ending `but was <403>` | Your token is missing the `users:read` or `users:write` scope |
| Every test fails with `but was <502>` | The GoREST API is down. Try again later |
| `failed to connect to the docker API` | Docker Desktop is not running. Open it and wait for **Engine running** |
| `MSYS_NO_PATHCONV=1` not recognised | You ran the Git Bash command in PowerShell. Use the PowerShell command |

## Reporting issues

Open the [Issues](https://github.com/PHall04/gorest-api-testing/issues) tab,
select **New issue** and choose **README issue** or **Test suite issue**.
Problems with the GoREST API itself should be reported to GoREST instead.

Never include your token in an issue. If you do, revoke it on your GoREST
account straight away.
