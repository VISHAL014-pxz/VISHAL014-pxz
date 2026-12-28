# Profile stats workflow

The [Update GitHub Stats workflow](../.github/workflows/stats.yml) generates the profile cards used in the README.

## Generated files

- [GitHub Stats](../profile/stats.svg)
- [Top Languages](../profile/top-langs.svg)

## Updating the cards

The workflow runs daily at 00:00 UTC (05:30 IST). To update immediately, open [Actions](https://github.com/VISHAL014-pxz/VISHAL014-pxz/actions/workflows/stats.yml), select **Update GitHub Stats**, and choose **Run workflow** on the main branch.

## Troubleshooting

1. Open the workflow run and inspect the failed step.
2. If card generation fails, check for GitHub API rate limits and retry later.
3. If saving fails, check whether repository rules allow the workflow token to push to main. The workflow requests `contents: write` for committing the generated SVG files.
4. Confirm both SVG files exist in the `profile/` directory and the README references them with relative paths.

The workflow uses the built-in GitHub token. Private repository statistics may be incomplete.
