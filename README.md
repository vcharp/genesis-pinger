# genesis-pinger

Public repo whose only job is to ping `https://genesis-omega-beige.vercel.app/api/tick`
every 5 minutes via GitHub Actions cron. Public repos get less aggressive
schedule throttle than private repos, so this gives Genesis a reliable tick
cadence without paid services or external accounts.
