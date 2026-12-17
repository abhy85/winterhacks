# Blanket Run 🧣

> Turning piles of donated blankets and jackets into deliveries that reach the people who need them this winter.

Built for **WinterHacks 2026** (WeMakeDevs × AWS Builder Center), Dec 17–20, 2026.

## The problem

Every winter, volunteer groups collect blankets and jackets at many collection points, while night shelters ask for specific things (e.g. "20 adult blankets, 10 kids' jackets"). Coordination happens over WhatsApp:

- Nobody knows what each collection point actually has right now.
- Two volunteers drive to pick up the same bundle, and a shelter gets nothing.
- A shelter's needs change mid-route and the update is lost in chat.

## What Blanket Run does

- **Collection points:** see live stock (blankets, jackets, by size) at each point.
- **Shelter requests:** shelters post and update what they need.
- **Claim a pickup:** a volunteer claims a bundle for a shelter. Claims are **atomic**: if two volunteers tap "Claim" at the same moment, exactly one wins and the other is told instantly.
- **Live updates:** every volunteer's screen updates in real time when stock, claims or needs change.
- **Deliver:** mark a delivery done; shelter needs and stock update automatically.

## The hard part

Keeping stock accurate when two volunteers claim the same bundle, or a shelter's needs change mid-route. We solve it with **DynamoDB conditional writes** (a claim only succeeds if the bundle is still unclaimed and stock is sufficient) plus **real-time subscriptions** so stale screens refresh immediately.

## Where AWS fits

| Service | Used for |
|---|---|
| **AWS Amplify (Gen 2)** | Hosting the React app + backend-as-code |
| **Amazon Cognito** | Volunteer / shelter sign-in and roles |
| **AWS AppSync** | GraphQL API + real-time subscriptions |
| **Amazon DynamoDB** | Collection points, stock, requests, claims (conditional writes for atomic claims) |
| **AWS Lambda** | Claim / deliver business logic |

_Architecture diagram: TODO_

## Tech stack

React + TypeScript + Vite · AWS Amplify Gen 2

## Run locally

```bash
npm install
npm run dev
```

AWS backend setup: TODO (Amplify sandbox steps).

## AI tools used

_List the AI coding tools used during the hackathon here (required by the rules)._

## Credits

Scaffolded with Vite (`react-ts` template).
