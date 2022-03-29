
= Setting up your tools



== XCode

[Optional] You need to install Xcode for Nokogiri gem. XCode is available in the App Store for free.

== Terminal client

[Optional] For terminal stuff iTerm is recommended over the built-in OS X terminal:

http://iterm2.com/

To get the `Alt + arrows` and `Alt + backspace` combos working, set up the following keyboard shortcuts in `Preferences > Profiles > Keys`:

-----
Alt + left: Send Escape Sequence, Esc + b
Alt + right: Send Escape Sequence, Esc + f
Alt + backspace: Send Hex Code, 0×17
-----

Alternatively you can use zsh : https://github.com/robbyrussell/oh-my-zsh.

-----
curl -OfsSL https://raw.githubusercontent.com/robbyrussell/oh-my-zsh/master/tools/install.sh
chmod 777 install.sh
./install.sh
chsh -s $(which zsh)
-----


== Package Management with Homebrew

For streamlined package management, install Homebrew (or just `brew`, as
we like to call it), which is like `apt-get` for OS X:

http://brew.sh/

You’ll find a list all the `brew` packages here:

https://formulae.brew.sh/

This is worth reading up on, since most of your Linux/Unix tools are
probably available for OS X as a Homebrew port, like `psgrep` or `wget`.


== Text editing with SublimeText

For text editing and IDE purposes we use SublimeText:

http://www.sublimetext.com/

You should get the v3 even if it’s in beta. We’re all using it without
any problems:

http://www.sublimetext.com/3

==== Sublime from the Command Line

To access sublime from the command line, put a symlink in `/usr/local/bin` like this:

`ln -s /Applications/Sublime\ Text.app/Contents/SharedSupport/bin/subl /usr/local/bin/subl`

To set Sublime as the default editor, add this to your `.bash_profile` or `.zshrc`:

`export EDITOR='subl -w'`

More info here: https://www.sublimetext.com/docs/3/osx_command_line.html

==== Plugins

most important:

* https://packagecontrol.io/installation
* gitgutter
* http://nategood.com/sublime-text-strip-whitespace-save
* install Rubocop

[source,yaml]
----
Preferences -> Package Settings -> Rubocop -> User Settings:
{
   // Note: If check_for_rvm and check_for_rbenv are both enabled,
   // the plugin will use RVM.
   "check_for_rbenv": true,
   "check_for_rvm":   false,

   "mark_issues_in_view": true
}
----

There are tons of plugins for Sublime, mostly written in Python. Here
are some useful ones:

* http://www.sitepoint.com/10-essential-sublime-text-plugins-full-stack-developer/
* https://www.sublimetext.com/docs/2/spell_checking.html
* https://github.com/titoBouzout/EncodingHelper
* https://github.com/titoBouzout/SideBarEnhancements
* https://github.com/SublimeText/MoveTab

==== Sublime and Ruby

A quick primer on Sublime & Ruby:

http://thunderboltlabs.com/blog/2013/11/19/efficiency-with-sublime-text-and-ruby/

== Source control with Git

You’ll also need Git, which can be set up with brew:

`$ brew install git`

Since OS X comes with Git already installed, the factory installed
binary in `/usr/bin` will take precedence over the brew install, so you’ll
need to add this to your `~/.bashrc` or `~/.zshrc`:

`export PATH="/usr/local/bin:$PATH"`

Check to see if the new version is active with `$ git --version`. You should see 2.3.x instead of the factory-installed 1.x.x.

For a visual Git client, SorceTree is a good choice:

http://www.sourcetreeapp.com/



== Install Ruby with rbenv

=== Install rbenv

For installing and managing Ruby versions we use rbenv:

https://github.com/sstephenson/rbenv

Use brew to install:

`$ brew install rbenv ruby-build`

On Ubuntu rbenv should be installed from git, see https://github.com/sstephenson/rben

Install ruby-build plugin to enable rbenv install command: https://github.com/sstephenson/ruby-build

Setup Ruby On Rails on Ubuntu 16.04: https://gorails.com/setup/ubuntu/16.0

=== Install Ruby

Rbenv can be used to install a specific ruby version, or when a directory has a `.ruby-version` file in it, it will install that version:

[source,bash]
----
# list all available versions:
$ rbenv install -l

# when in a directory with a .ruby-version file:
$ rbenv install

# or install a specific Ruby version:
$ rbenv install 2.1.6
----

To initialize rbenv, add this to your `.bash_profile` or `.zshrc` (make sure to add it to the end of it), then restart iTerm:

`eval "$(rbenv init -)"`

To skip gem doc installations, add the following line to your local `~/.gemrc` file:

`gem: --no-document`

=== Rbenv Plugins

After rbenv is set up, read up on and install these plugins:

==== rbenv-update

Update rbenv and all your plugins with a single command! https://github.com/rkh/rbenv-update

==== rbenv-binstubs

Never run `$ bundle exec` again! https://github.com/ianheggie/rbenv-binstubs

==== Other interesting plugins
----
rbenv-default-gems
rbenv-env
rbenv-vars
----



== Set up your GitHub account

=== Create an Account (if you don't have one)

If you don't already have a GitHub account, set one up based on these instructions:

https://help.github.com/articles/set-up-git/

=== Set up your SSH keys

Since you will be connecting with SSH, you need to set up your SSH keys as well:

https://help.github.com/articles/generating-ssh-keys/

=== Clone the TerraCycle App

If you're all set up, have someone add you to the TerraCycle organization as a collaborator, and verify that you have proper access by successfully cloning the TC app:

`$ git clone git@github.com:TerraCycleUS/terracycle-v2.git`

Request an example `.env` from a team member.

=== Setup rebase

Make all new branches to automatically use rebase:

`$ git config branch.autosetuprebase always`

=== Clone the TerraCycle Legacy Config repository

The TC app will use this, for ruby style and rubocop symlinks.

`$ git clone git@github.com:TerraCycle/legacy-config.git`

=== Create symbolic links

You can find the `.ruby-style.yml` file in the terracycle-v2 repository. 

[source,bash]
----
ln -s .ruby-style.yml .rubocop.yml
----

== Set up your Heroku account

All apps are hosted on Heroku, so you need to set up a Heroku account and give yourself access to the apps:

1. Create an account on Heroku if you don't already have one. Follow the instructions here: https://devcenter.heroku.com/articles/getting-started-with-ruby#set-up
2. Add yourself as a collaborator to all the apps you will be using so you can push and whatnot. Regarding this step, you will have your first(not sure) PR (Hint: you can find previous commits to check that)

. You should add your Heroku email to the collaborators' section in `config/heroku.yml`
. Add your public ssh key to the list of authorized keys `infrastructure/roles/common/files/authorized_keys`
. Add GitHub name to the list of collaborators in the `.github/CODEOWNERS`
. Add a line to the changelog file `./Changelog.md`
. Commit, push, and open PR

3. You have to upload your public key to Heroku: 

`$ heroku keys:add ~/.ssh/id_rsa.pub`

Check if was added:

`$ heroku keys`

To ensure that SSH checks for the key in the correct directory do :

`$ ssh -vT git@heroku.com`

== Running Additional Services with Homebrew

For the app we’ll also be using MySQL, Redis, and Memcached. These can
be installed with:

....
$ brew install mysql
$ mysql_tzinfo_to_sql /usr/share/zoneinfo | sed -e "s/Local time zone must be set--see zic manual page/local/" | mysql -u root mysql
$ brew install redis
$ brew install memcached
$ brew install postgresql@10 #consider next paragraph before running
....
(Currently we think that postgres 12 doesn't work well with Rails 5, that's why it is locked to version 10)

It is better to download the postgres related dmg from here: http://postgresapp.com/
(It is also recommended to use postgres server 10 as we all use that.)

As we use pgcrypto extension in other projects, install it for your template database

`$ psql template1 -c "CREATE EXTENSION pgcrypto"`

To easily manage your services and have them autostart with your Mac,
install the `brew services` command:

`$ brew tap gapple/services`

This is good for 2 things:

1.  Your services will be automatically added to `LaunchAgents`, making
them autostart with your system.
2.  You can now start/stop/restart all your services on demand:
--------------
$ brew services start redis
$ brew services stop mysql
$ brew services restart memcached
--------------

To make sure they are running, list your services with: `$ brew services list`

For more details:
https://robots.thoughtbot.com/starting-and-stopping-background-services-with-homebrew

== Postgres Database

You need to have Postgres installed on your machine. 

Copy the US production database to your local machine:

....
$ brew install --cask thor
$ thor resetdb:local --prod
....

Using additional argument `--seed` will import the database without extra tables

You can create a template database on your local machine to avoid downloading it every time, by:

`$ createdb new_db -T another_db`

== Install ImageMagick

Some gems use the ImageMagick library for image manipulation, and $ bundle install will fail if ImageMagick is not already present on the system.

The easiest way to install it is by using Homebrew:

```
$ brew install imagemagick
```

== Helper for bundle

You can find help here when capybara-webkit gem install fails during bundle: https://github.com/thoughtbot/capybara-webkit/wiki/Installing-Qt-and-compiling-capybara-webkit#macos-high-sierra-1013-macos-sierra-1012-el-capitan-1011-and-yosemite-1010

=== MySQL GUI with Sequel Pro

For an easy-to-use GUI to your MySQL database, use Sequel Pro:

http://www.sequelpro.com/

= Set up Dropbox and 1Password

== Dropbox

Dropbox is used to share lots of information here at TerraCycle, including our shared passwords.

1. Set up a Dropbox account on your MacBook. (brew install --cask dropbox)
2. Ask someone to share the `TerraCycle IT` folder with you.

== 1Password

We use 1Password to share our login details. 

1. Download and set up 1password: https://agilebits.com/onepassword/mac or https://1password.com/downloads/
2. Read the docs on how to access a shared vault: https://support.1password.com/guides/mac/share-a-vault.html (Hint: search for "Access a shared vault" on the page)
3. Add the shared vault in `TerraCycle IT` to your 1Password app.



= Reference .bash_profile file

Here is what a completed `.bash_profile` or `.zshrc` would typically look like if you followed all the steps (with some formatting and shortcuts thrown in):

[source,bash]
....
# Terminal colors
export CLICOLOR=1
export LSCOLORS=Exfxcxdxbxegedabagacad

# Set Sublime as default editor
export EDITOR='subl -w'

# Set up your path
export PATH="/usr/local/bin:$PATH"

# Useful shortcuts
alias l="ls -lahF"
alias s="subl"

# Rbenv initializer
eval "$(rbenv init -)"

# Pretty prompt colors
export NC='\e[0m' # No Color
export WHITE='\e[1;37m'
export BLACK='\e[0;30m'
export BLUE='\e[0;34m'
export LIGHT_BLUE='\e[1;34m'
export GREEN='\e[0;32m'
export LIGHT_GREEN='\e[1;32m'
export CYAN='\e[0;36m'
export LIGHT_CYAN='\e[1;36m'
export RED='\e[0;31m'
export LIGHT_RED='\e[1;31m'
export PURPLE='\e[0;35m'
export LIGHT_PURPLE='\e[1;35m'
export BROWN='\e[0;33m'
export YELLOW='\e[1;33m'
export GRAY='\e[0;30m'
export LIGHT_GRAY='\e[0;37m'

# Funky colored 2 line prompt (if you're in to that kind of thing...)
export PS1="\n$LIGHT_CYAN\$(date +%H:%M)$GREEN \u@\h $LIGHT_CYAN\w\n$GREEN\$ $NC"
....


= AsciiDoc Quick Syntax Reference

This doc is written in the AsciiDoc format, because GitHub MarkDown still doesn't support automatic TOC generation :P 

Here's a quick syntax reference:

http://asciidoctor.org/docs/asciidoc-syntax-quick-reference/
