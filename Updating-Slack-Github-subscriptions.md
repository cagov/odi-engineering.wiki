We use a Slack Github App to sync some notifications from Github to select Slack channels.

You can also install the Slack Github App in Slack app and authorize it with your github account to create issues from Slack or get Slack notifications when a PR is assigned to you.

## How to connect git repos to Slack channels
1. Locate Slack channel we want to get github updates.
`#odi-engineering-issues` (just issues)
`#code-movement` (code changes & PRs)

2. To administer: Make sure your Slack app has “GitHub” app installed.

3. Go to the Slack channel
To update the subscriptions use the command line interface `/github` - all commands available as `/github list`

4. List all active subscriptions in a channel
`/github subscribe list`

5. Figure out which repos to update

6. Github Admin, Add desired repos https://github.com/organizations/cagov/settings/installations

7. Go to Slack channel, subscribe a list: example: `/github subscribe cagov/11ty-build-system`

8. To make an "issues-only" subscription: `/github unsubscribe cagov/11ty-build-system deployments releases commits pulls`


