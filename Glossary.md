# Alpha Centauri

Alpha Centauri is a starter that a builder's tooling launches into a new, deployed project, so the tedious first-day setup is already done.

## Language

**Starter**:
Alpha Centauri itself: the repository every project is launched from.
_Avoid_: Template, boilerplate, scaffold

**Builder**:
The person starting a new project from the starter, using whatever tooling they like.
_Avoid_: User, consumer, developer

**Project**:
What a builder ends up with after launch: their own repository with no ties back to the starter.
_Avoid_: App, instance, fork

**Launch**:
The one-time process that turns the starter into a project, beginning before the project's repository exists and ending at a deployed Hello World.
_Avoid_: Setup, init, bootstrap, onboarding

**Pre-launch checklist**:
The steps only a human can do (accounts, logins, permissions) that must be complete before launch begins.
_Avoid_: Prerequisites, setup steps

**Add-on**:
An optional part of the stack, such as a database or email, that a builder chooses at the start of launch or never. Each chosen add-on adds its own items to the pre-launch checklist.
_Avoid_: Module, plugin, feature, extension

**Landing page**:
The public site that describes what the starter offers. It describes the starter; it is not a source of truth for it.
_Avoid_: Marketing site, homepage

**Throwaway launch**:
A real launch into a disposable repository and deployment, done to prove the starter still launches, then deleted.
_Avoid_: Test launch, dry run, smoke test
