# keep-warm

A GitHub Actions schedule that pings the Tsumugi Donuts API and BestBank every 5 minutes so
their free hosting does not put them to sleep. There is no code here, only
`.github/workflows/keep-warm.yml`. The repo is public so the minutes are free, and it holds no
secrets: the addresses it calls are public.

- GitHub can delay scheduled runs by several minutes when it is busy.
- GitHub turns off schedules in public repos after 60 days with no activity. If the emails say
  the workflow was disabled, open the Actions tab and press **Enable workflow**.
