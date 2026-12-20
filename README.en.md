![oldSorcerer · Java Platform Engineering · Hammerhall](assets/cover.svg)

[Русский](README.md) · [Hammerhall Workspace](https://github.com/Hammerhall/hammerhall-workspace) · [Platform](https://hammerhall.io/) · [Telegram](https://t.me/oldSorcerer)

# Aleksei Derevyannykh

I’m a Java developer and the founder of [Hammerhall](https://github.com/Hammerhall). I build tools that let developers open a project in their own IDE, write a solution and check it from the terminal. I develop the platform backend and lead the engineering lab.

## [Hammerhall Workspace](https://github.com/Hammerhall/hammerhall-workspace) · One environment for multiple projects

I built a Java 25 environment for IntelliJ IDEA and VS Code. With Docker and Dev Containers, you can open [Stream Forge and Spring Web Forge](https://github.com/Hammerhall/hammerhall-workspace/blob/1544ce97fbe5c1ce574e4709491da534139b8cf3/.devcontainer/hub/repos.txt) in a single container without installing a JDK on your host.

**What happens if the network drops halfway through setup?** I designed the [setup script](https://github.com/Hammerhall/hammerhall-workspace/blob/1544ce97fbe5c1ce574e4709491da534139b8cf3/.devcontainer/hub/prepare.sh#L83-L103) to clone each project into a temporary directory first. Run it again and it fetches the missing projects while leaving existing repositories and local edits alone.

[CI checks that setup is repeatable](https://github.com/Hammerhall/hammerhall-workspace/blob/1544ce97fbe5c1ce574e4709491da534139b8cf3/.github/workflows/obraz.yml#L222-L243) and [builds images for amd64 and arm64](https://github.com/Hammerhall/hammerhall-workspace/actions/workflows/obraz.yml).

## Three Hammerhall forges

I’ve worked with Java since 2018 and mentored developers since late 2021. In reviews, I like to change one requirement and see how the solution holds up. Here are three examples from my public projects.

**[Stream Forge](https://github.com/Hammerhall/project-stream-forge) · Algorithms with the Java Stream API**<br>
In [this film credits exercise](https://github.com/Hammerhall/project-stream-forge/blob/7f3d1ec7a5df8e202abbe056aa01afec125d88bc/src/main/java/io/hammerhall/streamforge/task/mind/level05/ignition/part02/ingot/mov/MovMind0027.java#L18-L28), the report groups directors by full name. If two directors with the same name worked on the same film, how do you count it exactly once?

**[Spring Context Forge](https://github.com/Hammerhall/project-spring-context-forge) · How the Spring container works**<br>
Two auction desks accept bids, yet the shared log stays empty. [Trace the problem to the bean configuration](https://github.com/Hammerhall/project-spring-context-forge/blob/6456000024906caec32008b95f1e31b5d072c7b2/src/main/java/io/hammerhall/springforge/context/task/mind/level04/collapse/part01/ore/auc/AucMind0002.java#L16-L51) and fix it while keeping `proxyBeanMethods = false`.

**[Spring Web Forge](https://github.com/Hammerhall/project-spring-web-forge) · HTTP API design**<br>
A client retries a payment before the first request finishes. How do you prevent a double charge? Each call to `pay` in the [auction simulator](https://github.com/Hammerhall/project-spring-web-forge/blob/a650c08f18478761f896e3cc443d443f45fd0d45/src/main/java/io/hammerhall/springweb/core/auc/InvoiceLedger.java#L91-L108) records a payment. The web layer has to handle retries.

## Tools, datasets and articles

**[Hammerhall CLI](https://github.com/Hammerhall/hammerhall-cli)** connects all three forges to the platform. Each login used to issue a fresh key. I [changed the sign-in flow](https://github.com/Hammerhall/hammerhall-cli/pull/3) so one key works across forges on the same machine. A [JUnit test](https://github.com/Hammerhall/hammerhall-cli/blob/e58e9a03b46c19355b663f10caf94b6b98023ed3/src/test/java/io/hammerhall/cli/command/LoginCommandTest.java#L199-L214) verifies that a valid key prevents a password prompt and a new key request.

**[Hammerhall Data](https://github.com/Hammerhall/hammerhall-data)** provides 12 practice datasets with 413 tables and about 2.15 billion rows across their full versions. Stream Forge automatically downloads a smaller sample for local use.

**[Hammerhall Ledger](https://github.com/Hammerhall/hammerhall-ledger)** is where I write about Java and Spring. [CI builds and runs the examples](https://github.com/Hammerhall/hammerhall-ledger/blob/32e646b767eb77e241f70053f3240829212ea15e/.github/workflows/examples.yml) before publication. A good place to start: [Your first unit test](https://github.com/Hammerhall/hammerhall-ledger/blob/32e646b767eb77e241f70053f3240829212ea15e/en/testing/02-first-test.md).

## Team development

In the Hammerhall lab, I plan sprints and review code with our team lead. I use AI in development and verify changes with tests.

At [Covenant Code](https://github.com/covenant-code), my open bootcamp, I broke down work for the team. Follow a group scheduling feature from [my issue](https://github.com/covenant-code/covenant-code-crm-service/issues/123) to [a contributor’s merged pull request with integration tests](https://github.com/covenant-code/covenant-code-crm-service/pull/148).

[Message me on Telegram](https://t.me/oldSorcerer) to talk about Java, developer tools or joining the Hammerhall engineering lab.
