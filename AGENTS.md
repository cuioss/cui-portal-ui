# cui-portal-ui

Multi-module Maven project with the JSF (Jakarta Faces) UI components of the CUIOSS Portal. Java 25+, Jakarta EE 10,
group id `de.cuioss.portal.ui`, parent `de.cuioss:cui-java-parent`.

## Build

Use the Maven wrapper. CI builds on Java 25 and 27 (`.github/project.yml`).

- Full build: `./mvnw clean install`
- One module: `./mvnw clean install -pl modules/portal-ui-api`
- Tests of one module: `./mvnw test -pl modules/portal-ui-runtime`
- One test: `./mvnw test -pl modules/portal-ui-runtime -Dtest=SomeTestClass#testMethodName`
- Pre-commit: `./mvnw clean verify -Ppre-commit` rewrites sources (licence headers and every configured OpenRewrite
  recipe, modernisation included, not only formatting): review the diff and commit it

## Code and tests

- Components are wired with Jakarta CDI. Configuration is MicroProfile Config; the portal keys start with `portal.`
  and their defaults are in the modules' `META-INF/microprofile-config.properties`.
- Tests use JUnit 5, Weld (`weld-junit5`) for CDI, EasyMock for mocks and Awaitility for asynchronous behaviour.
  `portal-ui-unit-testing` provides the test support that sibling modules use.

## Git workflow

`main` is protected: never push to it directly. Every change reaches it through a pull request and the merge queue,
which squashes.

1. Create a feature branch, commit and push it.
2. Open the pull request: `gh pr create --repo cuioss/cui-portal-ui --base main --title "<title>" --body "<body>"`
3. Wait for CI and the automated reviews: `gh pr checks --watch`
4. Handle every review comment (`gh api --paginate repos/cuioss/cui-portal-ui/pulls/<pr-number>/comments`):
   - clearly valid and fixable: fix it, commit, push, reply with what changed and resolve the thread
   - disagreed or out of scope: reply with the reason and resolve the thread
   - not certain: ask the user before acting

   Every comment gets a reply and its thread is resolved.
5. Do not merge or enable auto-merge unless the user explicitly says so; wait for their approval.
6. After the merge: `git checkout main && git pull`

## Releases

Merging a change of `release.current-version` in `.github/project.yml` to `main` publishes a release to Maven Central,
so change that value only as part of a release.
