# NYT Money Agent 7.0

## What this version does
- Finnish UI
- 0 € budget profile
- goal and time controls
- ranked opportunities
- confidence/evidence score
- claim separation: verified vs unknown
- source links
- concrete next steps
- server-side live-search integration via Tavily
- safe demo fallback without an API key

## Run
npm install
cp .env.example .env.local
# add TAVILY_API_KEY for live research
npm run dev

## Vercel
Import the repository/project, add TAVILY_API_KEY as an Environment Variable, deploy.

## Product truth
The demo includes one current-source-backed example from Saleshome and official Finnish tax guidance. This does not mean NYT has verified every employment term or guarantees the stated earnings. Live search results are leads until original offer terms are checked.

## Important
Do not market NYT as guaranteeing income. The app must show uncertainty, source, timestamp and user approval before any binding financial or contractual action.


## GitHub + Vercel quick deploy

1. Create a new GitHub repository, for example `nyt-money-agent`.
2. Upload all files in this folder to the repository root.
3. In Vercel choose **Add New Project** and import the GitHub repository.
4. Framework should be detected as **Next.js**.
5. Add `TAVILY_API_KEY` under Environment Variables if live web research is wanted.
6. Click **Deploy**.

Never commit a real API key. `.env*` is ignored by Git.
