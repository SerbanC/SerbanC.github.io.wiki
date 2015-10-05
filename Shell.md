# Shell:
TL:DR: ZSH + Oh-My-ZSH

#### ZSH Shell

OSX comes installed with a list of shells, of which BASH is the default. 
I like [ZSH](https://www.wikiwand.com/en/Z_shell) more, and it can be made into a more useful shell in some easy steps:

1. Check your ZSH version

   ```zsh
   zsh --version
   ```
2. Confirm ZSH location

   ```zsh
   which zsh
   ```
3. Confirm list of accepted shells

   ```zsh
   cat /etc/shells
   ```
4. Update ZSH with brew

   ```zsh
   brew install zsh
   ```
5. Confirm brew ZSH install location

   ```zsh
   ls -la /usr/local/bin/zs*
   ```
6. Add brew ZSH to list of approved shells

   ```zsh
   sudo vi /etc/shells
   ```
   File should look like this:
   ```
   /bin/bash
   /bin/csh
   /bin/ksh
   /bin/sh
   /bin/tcsh
   /bin/zsh
   /usr/local/bin/zsh <-- the line you're adding
   ```
7. Change shell to brew ZSH

   ```zsh
   chsh -s /usr/local/bin/zsh
   ```
8. Restart terminal
9. Confirm using new shell

   ```zsh
   which zsh
   ```
   Should return `/usr/local/bin/zsh` or
   ```zsh
   zsh --version
   ```
   should match `brew info zsh`

#### Oh-my-ZSH

So now you have and are using the latest version of ZSH, and updating will be nicely cared for by Homebrew. Next I'll get [Oh-my-ZSH](https://github.com/robbyrussell/oh-my-zsh), a framework for ZSH that adds easy theming, bundles of aliases, etc:

1. Curl it:
   `sh -c "$(curl -fsSL https://raw.github.com/robbyrussell/oh-my-zsh/master/tools/install.sh)"`
2. I use a theme that makes use of [Powerline](https://github.com/powerline/powerline), a shell plugin that adds some pretty nice eye-candy. It uses some glyphs that are only available in [Powerline Fonts](https://github.com/powerline/fonts) (icons for Git etc.). 
   After some attempts I decided to stick with [Menlo for Powerline](https://github.com/abertsch/Menlo-for-Powerline) (not in the above Fonts repo, it's made by someone else), because it's a nice terminal/code editor font. You'll need to download and install it normally in your Font Book. The preview might show some weird/broken glyphs. It's fine.
3. In order to properly display it, open iTerm2 and set the font in Preferences > Profile > [Default|Your profile] > Text to 12pt Menlo for Powerline for _both_ Regular and Non-ASCII fonts. I also played around with the horizontal/vertical spacing under each "Change font" to get the best out of it (for me it worked to set both fonts identically to the mark 7 horizontal, and mark about 6.75 vertical, both antialiased).
4. Now you can `sudo vim ~/.zshrc`, look for the `ZSH_THEME="robbyrussell"` line (`/robby` + Return) and set it to

   ```
ZSH_THEME="agnoster"
```
(make sure your cursor is anywhere inside the word "robbyrussel", type `ciw` (Change Inner Word), write `agnoster`, hit ESC, then `:wq` (Write & Quit))
5. At this point you can also add alias bundles to OMZSH if you want (I leave it alone). By default it adds only Git (which means you get a bunch of shorter Git commands like `gst` instead of `git status` and such) which you can review by typing `alias`.