### Fixing the CompatHelper workflow

I've taken from [here](https://lightrun.com/solutions/ad-m-github-push-action-remote-permission-to-git-denied-to-github-actionsbot/) the instructions to update the CompatHelper workflow that was failing.

It consists in modifying the following line in the YAML configuration file:
```
github_token: ${{ secrets.GITHUB_TOKEN }}
```
to
```
github_token: ${{ secrets.PAT }}
```
where `PAT` is a personal access token.