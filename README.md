# MailDoctor email check

Fail your build when your domain's email setup gets worse: SPF over the 10-lookup limit, a DKIM key gone, DMARC loosened, or a new sending tool that would fail DMARC.

Free, no API key. Uses the public [MailDoctor](https://maildoctor.dev) API.

```yaml
on:
  schedule: [{ cron: "0 6 * * *" }]   # daily
  workflow_dispatch:
jobs:
  email:
    runs-on: ubuntu-latest
    steps:
      - uses: maildoctor/email-check@v1
        with:
          domain: example.com
          min-grade: B          # A to F
```

The full report is added to the job summary. Outputs: `grade`, `score`, `report-url`.

If MailDoctor can't be reached, the step warns and passes, so an outage on our side never breaks your build.
