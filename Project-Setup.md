# Welcome to **OakCreekDB**

We’re so glad to have you join the team! This guide is meant to provide team specific information to help you get off to a great and productive start. 

## Table of Contents

### **[Quick Start](#quick-start-1)**

### **[Cucumber Testing](#cucumber-testing-1)**
- [Dependencies](#dependencies)
- [Running the Tests](#running-the-tests)

### **[Figaro](#figaro-1)**
- [Dependencies](#dependencies-1)
- [Syncing Configurations with Heroku](#syncing-configurations-with-heroku)

### **[Devise/MailCatcher](#devisemailcatcher-1)**
- [Dependencies](#dependencies-2)
- [Running MailCatcher](#running-mailcatcher)
- [Killing MailCatcher](#killing-mailcatcher)
- [Confirming your Email](#confirming-your-email)
- [Setting Permissions](#setting-permissions)

### **[Additional Notes](#additional-notes-1)**

## **Quick Start**
### Run the following:

#### Figaro Steps:
1. `$ bundle exec figaro install`
2. Replace the contents of the generated `application.yml` with the contents found in the #important thread on Slack.
3. If you are deploying
    1. `$ heroku buildpacks:add heroku/nodejs`
    2. `$ heroku buildpacks:add heroku/ruby`
    3. `$ heroku config:set RAILS_MASTER_KEY=<your-master-key>`
    4. `$ figaro heroku:set -e production`

#### Cucumber Steps:
1. `$ sudo apt-get update`
2. `$ sudo apt-get install g++ qt5-default libqt5webkit5-dev gstreamer1.0-plugins-base gstreamer1.0-tools gstreamer1.0-x`
3. `$ sudo apt install xvfb`
4. `$ bundle update`
5. Running tests
    1. `$ rails db:environment:set RAILS_ENV=test`
    2. `$ xvfb-run cucumber`

#### Devise Steps:

1. Register a user through the application
2. `$ rails c`
3. `@user = User.find(1)`
4. `@user.confirmed_at = "2019-11-20 02:04:17"`
5. `@user.approved = true`
6. `@user.admin = true`
7. `@user.save`

## **Cucumber Testing**
The following steps are required to run JavaScript dependent code with Cucumber.

### Dependencies
#### Gems
* **gem 'cucumber-rails'**
* **gem 'capybara'**
* **gem 'capybara-webkit', git: 'https://github.com/thoughtbot/capybara-webkit.git'**
* ~~gem ‘puma’~~  --  not required since we're using WEBrick server instead (keeping for reference)

#### Non-gems
* **[Qt (version 4.8 or greater)](https://github.com/thoughtbot/capybara-webkit/wiki/Installing-Qt-and-compiling-capybara-webkit#debian--ubuntu)**
    * `$ sudo apt-get update`
    * `$ sudo apt-get install g++ qt5-default libqt5webkit5-dev gstreamer1.0-plugins-base gstreamer1.0-tools gstreamer1.0-x`

* **Xvfb (X virtual framebuffer - used for headless browser usage)**
    * `$ sudo apt install xvfb` (required for headless JavaScript testing)
    * `$ bundle update` (need cucumber-rails version 2.0 - can check gem versions with ‘gem list’ command) 

### Running the Tests
#### Commands to Run
1. `$ rails db:environment:set RAILS_ENV=test`
2. `$ xvfb-run cucumber`

**NOTE:** Please see both the Figaro and MailCatcher pages

### Extra Documentation
#### Known Bugs
When running the tests, usually when you’re not on master, you are going to see the following warning:

`**DEPRECATED: Capybara::Helpers::normalize_whitespace is deprecated, please update**`

There are two options to resolve this as:

1. **Use a different version of capybara-webkit (What we are currently doing)**
    1. gem ‘capybara’
    2. gem 'capybara-webkit', git: 'https://github.com/thoughtbot/capybara-webkit.git'

2. **Downgrade capybara to 2.0**
    1. gem "capybara", '~>2.0'
    2. gem 'capybara-webkit

You can find the issue thread for this bug [here](https://github.com/thoughtbot/capybara-webkit/issues/1065).

## **Figaro**
[Figaro](https://github.com/laserlemon/figaro) is a simple, Heroku-friendly Rails app configuration using ENV and a single YAML filer.

This will move our keys to environment variables that we will then use where our keys are needed. These environment variables are set in the `application.yml` that is auto generated after setting up Figaro.

### Dependencies
#### Gems
* **gem 'figaro', '~> 1.1', '>= 1.1.1'**
    * `$ bundle exec figaro install`

#### Non-Gems
* **config/application.yml**
    * Replace the contents of the generated `application.yml` with the contents found in the #important thread on Slack.


**IMPORTANT NOTE:**
Figaro will generate a `application.yml` and will add it to the `.gitignore` automatically. 
**Make sure Git is never tracking this file and that it is not accidentally uploaded to the repository** - it contains all of our keys.

### Syncing Configurations with Heroku
#### Commands to Run
1. `$ heroku config:set RAILS_MASTER_KEY=<your-master-key>`
2. `$ figaro heroku:set -e production`

You can verify that the configurations have been set using the `heroku config` command.

## **Devise/MailCatcher**
#### **Devise**
[Devise](https://github.com/plataformatec/devise) is a flexible authentication solution for Rails with Warden.

#### **MailCatcher**
[MailCatcher](https://github.com/sj26/mailcatcher) runs a super simple SMTP server which catches any message sent to it to display in a web interface

Devise is the gem we are using for all of our authentication needs. One of its features we are using is Confirmable, which requires the user to confirm their email upon registration. Because we are working in a test environment, we need to use something to catch the mail which is what MailCatcher is for.

### Dependencies
#### Gems
* **gem 'devise', '~> 4.2'**
* **gem 'mailcatcher'**

### Running MailCatcher
#### Commands to Run
1. `$ mailcatcher --http-port 8081 --http-ip $IP --smtp-port 1025 --smtp-ip $IP`
2. Navigate to https://\<your-cloud9-aws-url-here>:8081

You can find your preview URL by clicking the Preview button on your AWS client, then copying the URL in the popup window.

### Killing MailCatcher
#### Commands to Run
1. `$ ps ax`
2. Find the mailcatcher process ID
3. `$ Kill -9 <mailcatcher-PID>`

![mailcatcher-process](https://i.imgur.com/j7aFTrc.png)
### Confirming Your Email
After registering, there are **two** ways of confirming your email:

#### **SQL Statements**

Navigate to a terminal and run the following:

1. `rails c`
2. `@user = User.find(1)`  
NOTE: this is assuming you have only registered one account so far
3. `@user.confirmed_at = "2019-11-20 02:04:17"`
4. `@user.approved = true`
    * While you are here, you can do permission setups if you’d like:
    * `@user.admin = true`
5. `@user.save`

You should then see yellow text indicating a SQL command has run and updated the user.

Your email should be confirmed.


#### **Through MailCatcher**

Once you navigate to MailCatcher and have received an email you should see the following:

![mailcatcher-email](https://i.imgur.com/JsCfrPO.png)

Clicking the link does nothing. You will have to copy the confirmation token by going to the **Source** tab.

Navigate to https://\<your-cloud9-aws-url-here>:8080\<copied-confirmation-token-path>

Your email should be confirmed.

### Setting Permissions
Navigate to a terminal and run the following:

1. `$ rails c`
2. `@user = User.find(1)`  
NOTE: this is assuming you have only registered one account so far
3. `@user.admin = true`
4. `@user.save`

You should then see yellow text indicating a SQL command has run and updated the user.

## Additional Notes
* Make sure to replace the `config.action_mailer.default_url_options` configurations in [test.rb](https://github.com/Kishanpa3/OakCreekDB/blob/master/config/environments/test.rb#L54) and [production.rb](https://github.com/Kishanpa3/OakCreekDB/blob/master/config/environments/production.rb#L117) with the URL to your app.
* A template of our `application.yml` can be found [here](https://github.com/Kishanpa3/OakCreekDB/blob/master/example_application.yml).
* You should set up [Heroku Scheduler](https://devcenter.heroku.com/articles/scheduler) to run separate recurring tasks that will automatically delete old cached files and inactive unconfirmed users.

[Source](https://docs.google.com/document/d/1Hyi1fmxhFoPGUFPSGnXc4C31GcHQyMyPjfh5wOK9MbA/edit?usp=sharing)
