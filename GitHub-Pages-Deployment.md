# GitHub Actions - Current Method
The website is rendered and published via a [GitHub Actions Workflow](https://github.com/r-devel/cran-cookbook/actions/workflows/publish2.yml) automatically from pushes (or merged PRs) to main.


# Local Deployment - Old Method

In your Terminal enter `quarto publish gh-pages` in the website directory of the project and enter 'Y' when prompted.

```bash
quarto publish gh-pages
? Update site at https://r-devel.github.io/cran-cookbook/? (Y/n) › Yes
From https://github.com/r-devel/cran-cookbook
```