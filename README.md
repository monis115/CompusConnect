# CampusConnect · User interface

CampusConnect coordinates admissions across nine staff and student roles. Agents can track applicants, submit telex details, request visa stamping and follow document returns.

[Companion backend](https://github.com/monis115/CampusConnect) · [Build scripts](package.json)

## Application tracking walkthrough

Follow a fictional applicant from an ID search through admission and visa updates. These illustrations use fictional data and show the workflow without running the application.

![Search by application ID → Review the admission decision → Check visa progress](docs/demo/preview.gif)

[Download the 15-second video](docs/demo/walkthrough.mp4)

[1. Search by application ID](docs/demo/step-1.png) · [2. Review the admission decision](docs/demo/step-2.png) · [3. Check visa progress](docs/demo/step-3.png)

## Local Docker sandbox

Run from the repository root with Docker Compose v2. This is a disposable development configuration. Use fictional records only.

```sh
docker compose -f compose.local.yaml up --build
```

Start the matching backend first. Open http://localhost:4200 after Angular finishes compiling. Run only one frontend at a time. The development server uses the browser on the Docker host. This runs the web client only.

Stop with `docker compose -f compose.local.yaml down -v` to discard sandbox data.

## How the application fits together

```mermaid
flowchart TD
  UI["Angular 20 portal"] -->|HTTP| API["Spring Boot 3.5.6 on Java 21"]
  API --> S["Agent and admissions services"]
  S --> J["Spring Data JPA"]
  J --> DB[("MySQL")]
```

## Run locally

Use Node.js 22.12 or a compatible later 22.x release and npm. Start the companion API first. Check the API base URL in the client configuration and confirm it points to a local instance. Keep live accounts and data out of development builds.

```sh
npm install
npm start
```

Open http://localhost:4200. If requests fail, check the destination in the browser Network panel and confirm the backend permits the local origin.

| Command | Purpose |
| --- | --- |
| `npm run build` | Compile the web application |
| `npm test` | Run the Angular test suite |
| `npm run watch` | Rebuild on changes during development |

## Demo walkthrough

1. Use a local test account with a fictional applicant assigned to an agent.\n2. Open the agent dashboard and locate the applicant.\n3. Show the document request and travel details screens. Avoid sending live notifications.

Capture only the application window. Exclude credentials, personal records, real documents and browser notifications.
