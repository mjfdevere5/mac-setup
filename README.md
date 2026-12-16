# Mac workstation playbook

_Fork from Jeff Geerling's mac-dev-playbook._

_Let's be honest, this is overkill if you only have a single mac. However, it's very useful as soon as you have multiple. For me, it has meant that I no longer need to lug around a large Macbook Pro; instead, I have a Mac Studio at home and a Macbook Air when travelling._

_Perhaps more importantly, it is the perfect project for learning about Ansible, which is one of the biggest open-source projects in the world, and a great skill to have if you have any interest in server management, "home labs" or anything like that._

_I recommend watching some of  Jeff's ["Ansible 101" series](https://www.youtube.com/playlist?list=PL2_OBreMn7FqZkvMYt6ATmgC0KAGGJNAN) if you'd like to learn about Ansible, and get enough of an understanding to understand this repo. The first six episodes are necessary to get the basics._

## Installation and new Mac setup

1. Run through Apple's mandatory setup wizard.

1. Avoid opening too many Finder windows before you have set Finder defaults that you are happy with, because the windows you have already opened will retain their config. (My `osx-defaults.sh` script (in the dotfiles repo's `scripts-setup` folder), which is invoked by this playbook, sets most of my preferred defaults.)

1. Sign into Internet Accounts:
	- iCloud for everything except for Mail, Contacts, Calendar.
	- Enable iCloud Drive and sync Desktop/Documents.
	- Personal Gmail for Contacts

1. Sign into App Store (since `mas` can't sign in automatically).

1. Install Command Line Tools, update PATH, install Ansible, and install Rosetta (if any of your apps require it).

	```sh
	xcode-select --install
	```

	Wait for the installer to finish, then:

	```sh
	export PATH="$HOME/Library/Python/3.9/bin:/opt/homebrew/bin:$PATH"
	pip3 install ansible
	```

	```sh
	sudo softwareupdate --install-rosetta
	```

1. Set up SSH key for GitHub:

	```sh
	ssh-keygen -t ed25519 -C "8040671+mjfdevere5@users.noreply.github.com"
	```
	
	(Just hit enter through the options.)
	
	Copy the public key:

	```sh
	pbcopy < ~/.ssh/id_ed25519.pub
	```

	Paste it into [GitHub key settings](https://github.com/settings/keys), and test connection with:
	
	```sh
	ssh -T git@github.com
	```

1. Clone this repo and install requirements, e.g.:

	```sh
	mkdir -p ~/coding
	git clone git@github.com:mjfdevere5/mac-setup.git ~/coding/mac-setup
	```

	```sh
	cd ~/coding/mac-setup
	ansible-galaxy install -r requirements.yml
	```

1. Configure the playbook, by editing `config.yml`  to suit your needs. This will override the variables in `default.config.yml`. (I try not to touch the defaults, for ease of tracking the upstream repo.)

1. Run the playbook, entering macOS password (must be admin) when prompted. The first time, run it from Apple's Terminal app, not iTerm (or any other terminal app the playbook sets up): an app that's open while the playbook writes its settings can overwrite them when it quits.

	```sh
	ansible-playbook main.yml --ask-become-pass
	```

	This playbook will:
	- Load `default.config.yml`, and `config.yml` if it exists.
	- Ensure the OSX command line tools are installed.
	- Ensure Homebrew is installed, and uses it to install packages/casks.
	- Ensure dotfiles are installed.
	- Ensure mas is installed, and uses it to install App Store apps.
	- Ensure dockutil is installed, and uses it to configure the dock.
	- Configure sudoers (I have this switched off).
	- Configure the Terminal app (I have this switched off).
	- Configure OSX settings and defaults via a script.
	- Ensure extra packages are installed, e.g. Composer, NPM, Pip, Ruby gems.
	- Configure Sublime Text.
	- Runs post-provision task files (nothing by default).

	> Note: If some Homebrew commands fail, you might need to agree to Xcode's license or fix some other Brew issue. Run `brew doctor` to see if this is the case.

1. Start Synchronization tasks:
	- Open Photos and make sure iCloud sync options are correct.
	- Ensure iCloud is syncing Documents and Desktop.

1. Manual config:
	- System Settings → Keyboard: Remove the shortcuts for Spotlight, set Globe key to do nothing. Might also need to go to → Sound to disable some of this stuff, if the `osx-defaults.sh` script hasn't fully worked.
	- Bitwarden: Enable TouchID, enable browser integration.
	- Google Chrome: Sign in to sync, and get Bitwarden extension working, enable TouchID.
	- Firefox: Sign in to sync, and get Bitwarden extension working, enable TouchID.
	- Raycast: Grant Accessibility, sign in, enable Cloud Sync, set the keyboard shortcut.
	- Raycast script commands: Cloud Sync doesn't sync script files (or, probably, the script folder setting), so once the dotfiles repo is on this Mac (the playbook clones it), add `~/coding/dotfiles/scripts-raycast` in Raycast Settings → Script Commands → Add Script Directory (older versions: Extensions → + → Add Script Directory). Hotkeys and aliases for the scripts do sync.
	- Rectangle: Grant Accessibility, use Spectacle settings, add shortcuts for thirds/sixths.
	- iTerm AI: Download the package ([link](https://iterm2.com/ai-plugin.html)), unzip and add to /Applications.
	- Google Drive: Sign in to my three accounts and configure.
	- iCloud Drive: In System Settings → Apple Account → iCloud → iCloud Drive, turn OFF 'Optimise Mac Storage'. When it's on, macOS quietly removes local copies of older Desktop/Documents files and keeps them only in iCloud, so Backblaze (which can only back up files that are actually on disk) silently stops backing them up.
	- Backblaze: Find the installer, install, grant Accessibility, go Settings → 'Inherit Backup State' from the previous Mac.
	- GitHub CLI: Run `gh auth login`, with SSH as usual.
	- Claude Code: Install via curl (probably `curl -fsSL https://claude.ai/install.sh | bash`), as a brew installation would not stay up-to-date.
	- VSCode: Add the Claude Code extension with `code --install-extension anthropic.claude-code`
	- Once the dotfiles repo is on this Mac (the playbook clones it), run `~/coding/dotfiles/scripts-bin/update-bin-symlinks` (by its full path the first time) to link the scripts into `~/bin`.
	- For everything else, just open the app, sign in, grant Accessibility as needed.

1. 🚧 TODO: Transfer a copy of all non-Documents non-Desktop files into the `$HOME` folder.
	- Archives [SHOULD LIVE ON A NAS]
	- coding [CAN ALSO BE CLONED IN, BUT MANUAL TRANSFER IS QUICKER]
	- Downloads [CONFIGURE TO SYNC WITH NAS]
	- Movies (ignoring Apple's "TV" folder) [SHOULD LIVE ON A NAS]
	- Music (ignoring Apple's "Music" folder) [SHOULD LIVE ON A NAS]

## Thereafter, keep macs in sync

Periodically, pull any changes and run the playbook:

```sh
ansible-playbook main.yml --ask-become-pass
```

> Note: You can filter which part of the provisioning process to run by specifying a set of tags using ansible-playbook's `--tags` flag, e.g. `--tags "osx,homebrew,dotfiles"`. See `main.yml` for all the tags. This shouldn't be necessary, since everything is idempotent and that is largely the point of using Ansible in the first place.