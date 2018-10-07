```yaml
Url: https://iilaurens.github.io/urlsave/pages/simple-form.html
Navigate:
  - Fill:
      Path: //*[@id="in"]
      Value: Anything
  - Click: //button
  - Click: //a[not(@href="#")]
Save: //td[@title="name"]
```