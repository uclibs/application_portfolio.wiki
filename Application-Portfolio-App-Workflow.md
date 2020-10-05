
# Development Workflow

1. Clone the application_portfolio repo<br />`git clone git@github.com:uclibs/application_portfolio.git`<br />`cd application_portfolio`

1. Create a new feature branch based on the **qa** branch<br />`git checkout qa`<br />`git pull`<br />`git checkout -b feature/#issuenum-branch-name`

1. Run bundler. (if bundler fails with mysql errors, comment out `gem 'mysql2'` in the Gemfile and run bundler again)<br />`bundle install`

1. Run the database migrations.<br />`bundle exec rake db:migrate`

1. Start the rails server.<br />`rails server`

1. Make sure the app is up and running.<br />[http://localhost:3000](http://localhost:3000)

1. Make your changes.

1. Commit your changes to local Git repository.

1. Run spec tests locally.  Make sure they all pass. <br />`bundle exec rake spec`

1. Push changes to remote feature branch. <br />`git push origin feature/#issuenum-branch-name`

1. On github.com, open a new pull request for your feature branch.

1. Make sure Coveralls tests passes. https://coveralls.io/github/uclibs/application_portfolio

1. After someone else has merged the pull request, delete the feature branch.  **Do not merge your own pull requests.**

1. Close the resolved issue.

# Deployment Workflow

### [Deploy to curly server](https://github.com/uclibs/application_portfolio/wiki/Deploy-using-Capistrano) (curly.libraries.uc.edu:3000)

1. Create a **release** branch based on the **qa** branch.<br />`git checkout -b release`

1. Make any changes and commits needed.

1. Push the release branch to GitHub<br />`git push origin release`

1. Run `cap curly deploy` and use `webapp` credentials for the deploy to succeed.

1. Make sure that environment variables have site, secret key for reCaptcha purpose.

### [Deploy to QA server](https://github.com/uclibs/application_portfolio/wiki/Deploy-using-Capistrano) (libappstest.libraries.uc.edu/application_portfolio)

1. Complete the Change Management Form.
  * Wipe Content
  * Request Security Scan
  * Request Accessibility Scan

1. Run through the [Manual Test Script](https://github.com/uclibs/application_portfolio/wiki/Manual-test-script-for-Application-Portfolio)  on QA.

1. Update the CHANGELOG.md with changes for this release

1. Deploy to QA branch using curly.<br />`cap qa deploy`

### [Deploy to Production server](https://github.com/uclibs/application_portfolio/wiki/Deploy-using-Capistrano) (libapps2.libraries.uc.edu/application_portfolio)

1. Make sure you've run manual test script on QA server (libappstest.libraries.uc.edu/application_portfolio).

1. Merge the qa branch into the master branch <br />`git checkout master`<br />`git pull`<br />`git merge qa`

1. Push the master branch to GitHub<br />`git push origin master`

1.  In the master branch, tag a new release in Git and push it to the remote.<br />`git checkout master`<br/>Example- `git tag -a v1.4.0 -m '10-01-2014'`<br />`git push --tags`

1. Update the CHANGELOG.md with changes for this release

1. Deploy to Production after Change Management Request is APPROVED.<br />`cap production deploy`

1. Make any needed changes to the server environment (cron jobs, etc.)<br/> 
   * Recaptcha keys

1. [Close the milestone if not already done](https://github.com/uclibs/application_portfolio/milestones)
