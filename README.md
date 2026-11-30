# setup-regwright

Run Stata `.do` files in GitHub Actions with [Regwright](https://regwright.com): no Stata licence
server, no seat checks.

```yaml
- uses: Huckcity/regwright-action@v1
  with:
    licence: ${{ secrets.REGWRIGHT_LICENSE }}   # CI/Server key; omit for Regwright Free (≤ 1,000 obs)
- run: regwright -b do code/master.do            # writes code/master.log, like `stata -b`
- uses: actions/upload-artifact@v4
  with: { name: logs, path: "**/*.log" }
```

Runners: Linux (x64, arm64), macOS (Apple silicon, Intel), Windows x64. MIT licensed (this action).
Regwright itself is a commercial product by ALGD LTD; Stata is a trademark of StataCorp LLC, which is
not affiliated with Regwright.
