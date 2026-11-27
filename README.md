 # Web Engineering Lab 07

Next.js (App Router, TypeScript) app with Server Components, routing and Server Actions.

Sir Syed CASE Institute of Technology, Islamabad

## Pages

- `/` Home
- `/office-hours` Office hours table loaded on the server from `data/slots.json`, with a `BookButton` Client Component
- `/feedback` Feedback form saved with a Server Action into `data/feedback.json`, page refreshed with `revalidatePath`

## Run

```
npm install
npm run dev
```

Production check:

```
npm run build
npm start
```

Open http://localhost:3000

## Structure

```
app/
  layout.tsx
  page.tsx
  globals.css
  office-hours/
    page.tsx
    BookButton.tsx
  feedback/
    page.tsx
    actions.ts
lib/
  slots.ts
  feedback.ts
data/
  slots.json
```

## Author

Wajiha 
