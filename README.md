# II PUC Computer Science – Next.js Quiz

This is a Next.js App Router project for the existing 12-chapter MCQ quiz. The original responsive quiz is kept as `public/quiz.html` and loaded by the Next.js home page. This preserves its question bank, answer feedback, chapter switching, pagination, progress, scoring, mobile layout and desktop layout without rewriting or dropping quiz behaviour.

## Requirements

- Node.js 20.9 or newer
- npm

## Run on your Windows computer

1. Extract this ZIP file.
2. Open the extracted `ii-puc-nextjs-quiz` folder.
3. Open Command Prompt in that folder.
4. Run:

   ```bash
   npm install
   npm run dev
   ```

5. Open `http://localhost:3000` in Chrome, Edge or Firefox.
6. To stop the local server, press `Ctrl + C` in Command Prompt.

## Check a production build locally

```bash
npm run build
npm run start
```

Then open `http://localhost:3000`.

## Host it free on Vercel (recommended)

1. Create/sign in to a GitHub account at https://github.com.
2. Create a new repository, for example `ii-puc-computer-science-quiz`.
3. Upload the contents of this extracted project folder to that repository. Upload the folders `app` and `public`, plus `package.json`, `next.config.mjs`, and the other root files. Do not upload `node_modules`.
4. Create/sign in to https://vercel.com using the same GitHub account.
5. In Vercel, choose **Add New → Project**, then import the GitHub repository you just created.
6. Keep the detected framework as **Next.js** and keep the default build settings. Click **Deploy**.
7. When deployment finishes, Vercel gives you a public `*.vercel.app` address. Share that address with students.

Whenever you update the project and push the changes to the connected GitHub repository, Vercel automatically creates a new deployment.

## Important

- The quiz currently runs entirely in each visitor's browser. It does not need MySQL or a server-side database.
- Each student's answers and score are held in that student's browser session; this version does not collect or store student results centrally.
- `public/quiz.html` is the quiz file. Keep its filename as `quiz.html`, or update the iframe path in `app/page.jsx` if you rename it.
