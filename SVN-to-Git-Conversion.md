# SVN to Git Conversion

The das2java sources were converted from two different SVN repositories to git while
retaining history back to 2003.  This was possible thanks to the 
[svn-all-fast-export](https://github.com/svn-all-fast-export/svn2git) provided by the
KDE project.  Here's the recipe that was followed for the conversion process.

## Get svn-all-fast-export tool
Get the svn-all-fast-export tool and read about it: 
```bash
apt install svn-get-all-fast-export
man svn-get-all-fast-export
```
if the package is not available from your distribution clone the svn-all-fast-export
git repository and build it from source.

## Rsync the raw SVN repositories

Get a copy of the server files using rsync. Don't use the same name for the
output directory that any of the new repos may use.  The `--delete` option
is used below in case you've run rsync before and want to make sure the local
copy only contains files that are available at the remote source.  It will not
affect the remote source location.
```bash
rsync -avP --delete USER@saturn:/PATH/TO/REPO/das2/ ./das2_svn_repo/

ssh -t USER@shell.sourceforge.net create
rsync -avP --delete USER@shell.sourceforge.net:/home/svn/p/autoplot/code/ ./ap_svn_repo/
```

## Creating the Authors Map

Make an authors file for all commits to a given branch. 
**NOTE:** All paths given after /das2_svn_repo/ below are repository paths and have
nothing to do with the file layout underneath the repository directory. So:
```
file://$(pwd)/das2_svn_repo/           <-- Path to local copy of the repository
dasCore/community/autoplot2011/trunk   <-- Virtual path within the repository
```
Here's an example.  You'll probably have to run this multiple times for various
branches in your repository:
```bash
svn log --quiet file://$(pwd)/das2_svn_repo/dasCore/community/autoplot2011/trunk | \
   grep -E "r[0-9]+ \| .+ \|" | cut -d'|' -f2 | sed 's/ //g' | sort | uniq > \
   authors.txt
```

Note that if a branch is missing in the HEAD version of your SVN repository
the path in a particular version of the repository may be specified using the
`@` symbol after the path.  For example:
```bash
file://$(pwd)/das2_svn_repo/dasCore/netbeans_trunk@9324
```

All git commits require an email address.  Each line of the `authors.txt` file
used by the conversion rules below looks similar to:
```
eewest  Edward West <edward-west@users.noreply.github.com>
jbfaden  Jeremy Faden <jbfaden@users.noreply.github.com>
cwp  Chris Piker <cpiker@users.noreply.github.com>
```
and so on.

# Build the Rules File

Follow the source paths as they move around the repository back to the original location
at revision 8.  This involves many commands like:
```
svn log -v --stop-on-copy \
  file://$(pwd)/das2_svn_repo/core/stable/dasCore/src/main/java/org/das2/graph/DasAxis.java
```
It's probably easiest to pick an old representative file that was committed 
very early in the project, such as `DasAxis.java` or `QDataSet.java`.  Each
time log output stops.  Amend the path, set to the next earlier revision 
number and start again:
```
svn log -v --stop-on-copy \
  file://$(pwd)/das2_svn_repo/dasCore/netbeans_trunk/src/org/das2/graph/DasAxis.java@9324
```
Keep playing out the logs, jumping to earlier and earlier locations going back
to the original commit.  The resulting rules files manually created via this
process are provided at the end of this page.

# Run the rules

Run the rules to create a bare git repository, i.e. one with no working files:
```bash
svn-all-fast-export --identity-map=authors.txt --rules=dasCore.rules \
  --stats --add-metadata --dry-run das2_svn_repo
```
Base on the rules file below this creates the a bare `das2java` git 
repository.  To convert this to a standard git repository, and to repack
the objects:
```bash
cd das2java
mkdir .git
mv * .git
git config --local --bool core.bare false
git reset --hard
git repack -a -d -f --window=250 --depth=250
```
Repacking git repositories created by svn-all-fast-export is **essential** for
better performance down the road.  The size of repository can be collapsed
by *half or more*.

Next run the rules file on the autoplot SVN repository.  Again this is the
actual as rsync'ed from SourceForge, *not* a working copy.  The rules file
referenced in this command is provided below as well.

```bash
svn-all-fast-export --identity-map=authors.txt --rules=QDataSet.rules \
  --stats --add-metadata --dry-run ap_svn_repo
```
Now turn it into a standard git repoistory and repack the deltas:
```bash
cd qdataset
mkdir .git
mv * .git
git config --local --bool core.bare false
git reset --hard
git repack -a -d -f --window=250 --depth=250
```

# Combine the two repositories

Git commits are tagged by globally unique hash values.  This means 
that two different git repositories may be merged while maintaining
history, but there is a catch.  The paths within each repository
must be different.  We are able to merge the `das2java` and `qdataset`
because the rules files have been carefully crafted to avoid using
the same top level paths at **any** revision.

To combine git repositories, start with the oldest one (by date) and
add the newer one:
```bash 
cd das2java
git checkout main  
git remote add -f qdataset /path/to/new/repo/qdataset
git merge --allow-unrelated-histories qdataset/main     # other repo/branch
```
Now test that SVN numbers are findable in both:
```bash
git log --follow QDataSet/src/org/das2/qds/QDataSet.java
git log --follow dasCore/src/org/das2/graph/DasAxis.java
```
Remove the remote tracking branch that leads to local qdataset repository:
```bash
git branch -r -d qdataset/main
```
# Put it on github

The tagline to include after creation:

The original das2 library.  Provides interactive publication-ready 2-D plotting


Delete and recreate das2java github project.  Don't include a README or 
license just leave it blank.  Then

```
git remote add origin git@github.com:das-developers/das2java.git
git branch -M main
git push -u origin main
git checkout original
git branch -M original
git push -u origin original
```
