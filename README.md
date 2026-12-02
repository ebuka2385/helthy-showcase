# Helthy

**A fitness and nutrition app with 5,000+ registered users.**

[Visit Helthy](https://helthy.app) · [Chiebuka's GitHub](https://github.com/ebuka2385) · [LinkedIn](https://www.linkedin.com/in/chiebuka-onyejesi/)

Helthy brings meal logging, workout tracking, and personalized coaching into one mobile app. This repository is a public overview of my work on the product. The production application and its development history remain private.

## My role

I'm Chiebuka Onyejesi, a co-founder and engineer on Helthy. I built the mobile app and backend with my co-founder. My work spans product flows, API development, data modeling, AI integration, and ongoing fixes based on how people use the app.

## What users can do

- Log meals and track nutrition.
- Record workouts and follow progress toward fitness goals.
- Get personalized coaching informed by their activity.

## Engineering work

The mobile app uses React Native and TypeScript. A Fastify backend handles application requests, with PostgreSQL and Prisma for persistence. Personalized coaching uses Claude.

```mermaid
flowchart LR
    App[Mobile app] --> API[Application API]
    API --> Data[(Application data)]
    API --> Coach[AI coaching]
```

This diagram describes the broad application flow; it is not a production infrastructure map.

Building and maintaining Helthy has involved both adding features and handling details that affect everyday use: keeping meal logs on the intended day, preserving workout notes, improving onboarding, and making support submissions more reliable.

## Product scale

Helthy has **5,000+ registered users**, as reported by the founders in December 2026. Registered users are not a measure of monthly active users or paid subscribers.

## About this showcase

This is documentation for a commercial product, not a runnable copy or an open-source release of Helthy. The product link above is the public way to explore the app. No production source, credentials, customer records, or private Git history are distributed here.

For a discussion of my work, [contact me on LinkedIn](https://www.linkedin.com/in/chiebuka-onyejesi/).
