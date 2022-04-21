- [ ] Try to name the repo wisely  - a confusingly named makes collaboration more difficult and time-consuming.
     - Some tips: try to use consistent patterns
     - Avoid random abbreviations
     - Think about: what is the service? What is the scope of the repo?
     - Imagine the project a year from now
     - Get feedback from team
- [ ] Add engineering team to repo.
     - cagov/[repository] > Settings > Collaborators & teams > Add teams. 
     - Choose **cagov/engineering** as a team member.

- [ ] Auto-delete branches when pull request is closed (optional).
     - cagov/[repository] > Settings > Options. 
     - Check **Automatically delete head branches** 

- [ ] Add repo to a board.
     - cagov/projects/[Name of Project] > Menu > ... > Settings > Linked Repositories > **Link a repository**
     - Choose the repo. Click **Link**

- [ ] Add Slack notifications 
     - See [documentation](https://github.com/cagov/odi-engineering/wiki/Updating-Slack-Github-subscriptions)

- [ ] Write a README (see [guide](https://github.com/cagov/design-system/wiki/Component-README-template-(DRAFT)) for recommendations)

- [ ] Enable Dependabot 
     - cagov/[Name of Project] > Settings > Security > Code security and analysis > **Dependabot alerts** 
     - Enable
     - One alerts are enabled, cagov/[Name of Project] > Settings > Security > Code security and analysis > **Dependabot security updates**
     - Enable
     - Typically, this is all you need to do. If you want to modify the default behavior follow [GitHub's documentation](https://docs.github.com/en/code-security/dependabot/working-with-dependabot/managing-pull-requests-for-dependency-updates)



