## Overview

Python is the programming language that the bulk of our server-side application code is written in so it is imperative that we keep it up to date.  This affords us a few nice things:

* Helps stave off technical debt and accounts for any security issues
* Gives us access to new language features and modules
* Helps with keeping our dependencies up to date as well as support for older versions of the language drop off
* Helps with keeping our cloud.gov environments up to date and functioning properly as Cloud Foundry only supports the most recent stable releases

News and updates of upcoming Python releases (either maintenance releases or new major versions) can be found on the [Python Insider blog](https://blog.python.org/), which you can also subscribe to (side note:  It might be worth setting up a subscription to the RSS feed and have it go into Slack for announcements!) directly.  Two or three times a year, a new major version is released and there are usually several maintenance releases made in between so it is important to stay on top of the news.

## Considerations before updating

There are several things to keep in mind before going through the update process:

* What dependencies will also need to update to account for the new version (note:  these should all be kept routinely up to date independently as it is!)?
* Does CircleCI support the new version?
* Does cloud.gov (Cloud Foundry) support the new version?
* Is it available through [`pyenv`](https://github.com/pyenv/pyenv) for installation?

Be sure to do a bit of research before updating Python to make sure that it will run properly in all environments!

**NOTE:**  The reason why we use `pyenv` is because most machines come with Python pre-installed, but it is an older version and coupled with other system-level dependencies.  We don't want to use it but we also don't want to render our machines unusable, so `pyenv` allows us to install and manage multiple versions of Python independently while retaining the system-level setup.

If all of these things check out and it is safe to update, then proceed on to go through the process.

## Updating Python

The update process is relatively light-weight; the bulk of the work is in the testing.  Here are all of the steps at a high level:

* Install the new version locally via [`pyenv`](https://github.com/pyenv/pyenv) (be sure to update `pyenv` first)
* Create a new virtual environment against the new version installed
* Create a new branch off of `develop` to account for the modifications to the code that have to happen
* Run the application to see if it starts up and things generally work
* Run the full test suite
* Fix any issues and install dependency updates as necessary
* Modify [`README.md`](https://github.com/fecgov/openFEC/blob/develop/README.md) to account for the new version being used by the project
* Modify [`runtime.txt`](https://github.com/fecgov/openFEC/blob/develop/runtime.txt) in the project root contain the new version, using `.x` at the end to automatically use the latest minor release in cloud.gov (e.g., `3.6.x`)
* Modify [`circleci/config.yml`](https://github.com/fecgov/openFEC/blob/develop/.circleci/config.yml) to load the new Docker image for the testing environment
* Commit all changes, push the branch to GitHub, and create a PR for review
* Check that CircleCI passes all tests
* Optional: you can do a manual deploy of the branch to the `dev` space to make sure the application deploys properly
* Merge the PR into the `develop` branch

Let's dive into these steps a bit more by focusing on the **local** changes and code modifications, the **CircleCI** changes, and lastly the **cloud.gov** changes.

### Local changes

**NOTE:  Before starting, make sure your `develop` branch in Git is up to date and make a new branch for working on the Python update.**

First, make sure you are running the latest version of [`pyenv`](https://github.com/pyenv/pyenv); if you already have it installed, be sure to upgrade it.  On a Mac, it's easiest to do all of this with [`homebrew`](https://brew.sh/).  To install it if you don't already have it:

```sh
brew update
brew install pyenv
```

And to update it if you do:

```sh
brew update
brew upgrade pyenv
```

Be sure to follow any instructions output by the installation, namely [the steps found here (starting at step 2)](https://github.com/pyenv/pyenv#basic-github-checkout).

With `pyenv` installed/updated you can now install Python itself on your system.  To see which versions are available, you can run this command:

```sh
pyenv install -l
```

A rather large list will display, but the versions that we care about are the ones listed purely by version number  at the beginning of the output.  To install a new version, run this command, where `<version>` is the desired version number (e.g., `3.6.4`):

```sh
pyenv install <version>
```

When this finishes, you are ready to start using the new version of Python installed.  The next thing you'll want to do is create a new virtual environment with it.  I recommend keeping your existing one until you're sure the new version is working fine with everything.  How you want to create the new virtual environment is up to you; `pyenv` can manage them for you or you can create one manually.  Just be sure the new version of Python you installed is the active Python first!  You can check this with `pyenv` by running this command:

```sh
pyenv version
```

*Note:  (You can also see all versions currently installed by running `pyenv versions`)*

Once the new virtual environment is created be sure to activate that as well, then reinstall all of the Python dependencies with this command:

```sh
pip install -r requirements.txt -r requirements-dev.txt -r requirements-locust.txt
```

When you reinstall the dependencies into the new virtual environment you may run into an installation issue.  If you do it is likely because a dependency needs to be updated to support the new version of Python.  Work through the error, updating the `requirements` file(s) as necessary with the new dependency versions (you can check dependency versions at [PyPI](https://pypi.python.org/pypi)), and see if that resolves it.

If no new version of the dependency works with the new version of Python, then it may not be a good time to update Python just yet.  To get yourself back to the previous version you had working, deactivate the virtual environment, switch the older version of Python you have installed with `pyenv`, and re-activate the older virtual environment to resume previous work.

If things do install fine, then it's time to start testing that the application still works fine.  Run the application locally and poke around, seeing if anything crashes unexpectedly.  At this point you should also run the full test suite locally with `py.test`.  If anything breaks during this local testing, work through the error(s) and see if they can be fixed, making any modifications necessary.

Once everything is working and all changes are accounted for, be sure to commit all work done so far in the new branch.