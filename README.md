# net-probe-reports

Results from **home reporters** of [net-probe-tmp](https://github.com/Atvriders/net-probe-tmp): the same outside-in speed and
ping check as the cloud runs, measured from other people's own internet connections with a small Docker container.
The dashboard is at <https://atvriders.github.io/net-probe-tmp/> (pick a reporter under "From").

- `results.csv`: one row per check. Columns are explained in net-probe-tmp's README; `source` is the reporter's name.
- Each reporter writes here with its own deploy key (Settings → Deploy keys). Delete a reporter's key there to stop it.
- This repository only holds data: GitHub Actions are switched off, and `main` can't be force-pushed or deleted.
