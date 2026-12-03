# lab-food-delivery

A demo app for food delivery, inspired by [iFood](https://www.ifood.com.br/) and [UberEats](https://www.ubereats.com/br/).

See it live at: [https://lab-food-delivery.vercel.app/](https://lab-food-delivery.vercel.app/)

## Stack

- Next.js 16;
- TypeScript;
- Tailwind CSS;

## Automations

- Every PR runs tests;
- Every push to 'main' runs tests;
- Every push to 'main' is automatically deployed to Vercel;

## Writing tests

We must test behavior, not implementation.

- A test must render a component, interact with UI, then check rendered output.
- Use React Testing Library to render and interact with UI.
- Use MSW to mock network requests and API calls.

## Developing locally

Running app:

```bash
$ cd lab-food-delivery/frontend
$ npm ci
$ npm run start:local
```

Running tests:

```bash
$ cd lab-food-delivery/frontend
$ npm ci
$ npm run test
```
