

This doc describes the process to set up a Godot + git + vscode + Claude Code + Docker project and the issues I had doing so.

I followed this video to set up vscode + docker + claude code: https://www.youtube.com/watch?v=VB68aY71bTI

** Install or Upgrade Docker Desktop **

* I had to remove and install from scratch on the Mac rather than using the in-app upgrade

** Install and Configure VS Code **

** Download .devcontainer configuration **

From here: https://github.com/anthropics/claude-code/
Edit /.devcontainer/init-firewall.sh; add -exist to "ipset add" commands to fix a race condition
