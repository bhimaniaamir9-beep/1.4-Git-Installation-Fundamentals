# 1.4-Git-Installation-Fundamentals
1. Installing Git & Verifying Setup
Install Git for your operating system, ensure git is available on your PATH, and check the installed version:
Windows: Download and run the installer from git-scm.com. During setup, keep the default option Git from the command line and also from 3rd-party software so Git is added to PATH, then open Git Bash, PowerShell, or Command Prompt.

macOS: Install Xcode Command Line Tools (xcode-select --install) or install Git via Homebrew (brew install git).

Linux (Ubuntu/Debian): Run sudo apt update && sudo apt install git.

Verify installation in your terminal:
git --version

2. Configuring Your Global Git Identity
Link your commits to your name and email address (use the email address associated with your GitHub account or a users.noreply.github.com address):

Bash

git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
git config --list

3. Initializing a "Recipe Collection" Repo & Inspecting .git
Create a project folder for your recipe collection (separate from any Doctor Finder project), initialize Git, add recipes.txt, commit it, and inspect the .git directory:

Bash
mkdir recipe-collection
cd recipe-collection
cat << 'EOF' > recipes.txt
1. Masala Chai - Tea leaves, water, milk, ginger, cardamom
2. Veg Pulao - Basmati rice, mixed vegetables, whole spices, ghee
EOF
git init
git add recipes.txt
git commit -m "Add initial recipes.txt with Masala Chai and Veg Pulao"
ls -la .git
Inside .git, you will typically see:

HEAD: Points to the currently checked-out branch reference (for example, ref: refs/heads/main).

config: Stores repository-specific Git settings and remote URLs.

objects/: Stores compressed Git objects (blobs for file contents, trees for directory snapshots, and commits).

refs/: Stores branch and tag pointers (refs/heads/..., refs/tags/...).

hooks/: Sample scripts that can run automatically at specific Git lifecycle events.

4. Cloning a Playlist/Movie Repo & Listing Files
Clone a public repository related to music playlists or movie lists and list its files (ls -la on macOS/Linux/Git Bash, or dir in Windows Command Prompt):

Bash
git clone https://github.com/octocat/Spoon-Knife.git
cd Spoon-Knife
ls -la
(Replace the URL with any public music playlist or movie list repository you choose—such as a sample Spotify or movie-watchlist demo repository—and list the files inside that cloned folder.)

5. Five Atomic Commits for wishlist.txt & Pushing to GitHub
Each commit below adds only one item to wishlist.txt so every commit stays small, focused, and atomic:

Bash
# Make sure you are inside your initialized repository (e.g., recipe-collection)
echo "1. Try new cafe" > wishlist.txt
git add wishlist.txt
git commit -m "Add wishlist item: Try new cafe"

echo "2. Watch latest movie" >> wishlist.txt
git add wishlist.txt
git commit -m "Add wishlist item: Watch latest movie"

echo "3. Read a data science book" >> wishlist.txt
git add wishlist.txt
git commit -m "Add wishlist item: Read a data science book"

echo "4. Visit a weekend art exhibition" >> wishlist.txt
git add wishlist.txt
git commit -m "Add wishlist item: Visit a weekend art exhibition"

echo "5. Learn a new Python library" >> wishlist.txt
git add wishlist.txt
git commit -m "Add wishlist item: Learn a new Python library"
Check your commit history with git log --oneline, create a new repository on GitHub, and push your branch:

Bash
git branch -M main
git remote add origin https://github.com/<your-username>/<your-new-repo>.git
git push -u origin main
