|hg|git|
|-|-|
| hg cat -r <rev> some_file | git show <rev>:some_file |
| hg clone http://hg.host.org/project.hg | git clone git://git.host.org/sympy.git |
| hg clone -U http://hg.host.org/project.hg | git clone --bare git://git.host.org/project.git |
| hg diff | git diff HEAD |
| hg diff -r A -r B | git diff A^..B |
| hg status | git status |
| hg status –c | git ls-files -t | grep '^H' |
| hg manifest | git ls-tree -r --name-only --full-tree HEAD |
| hg parents | git show --pretty=format:'%P' -s |
| hg commit | git commit -a |
| hg record | git add -p; git commit<br/># or, for a more detailed interface: <br/>git add -i; git commit |
| hg email -r tip | git send-email HEAD^ # or: git format-patch HEAD^ ; git send-email 0001-Add-whitespace.patch |
| hg view | gitk, git gui |
| hg help command | git help command |
| ~/.hgrc | ~/.gitconfig |
| .hg/hgrc | .git/config |
| hg paths | git remote -v |
| editing paths in .hg/hgrc | git remote add name url<br/># see "git help remote" for more info how to edit paths; alternatively, you can edit them by hand in .git/config too |
| .hgignore | .gitignore |
| .hg/hgrc [ui] ignore | .git/info/exclude |
| hg add | "# (note, it adds _content_ to index; can work on a hunk-by-hunk basis with -p!)<br/>git add" |
| hg rm | git rm |
| hg push | git push |
| hg pull | git fetch |
| hg pull -u | git pull |
| hg addremove | git add -A (or: git add .; git ls-files --deleted xargs git rm)<br/>-A adds everything in the working tree, including new and deleted files |
| hg revert -a | git reset --hard |
| hg revert some_file | git checkout some_file |
| hg revert -r <rev> <file> | git checkout <rev> -- <file> |
| hg revert -r <rev> | git show <rev> | git apply -R |
| hg purge | git clean -fd |
| hg purge --all | git clean -fdx |
| hg strip 2fccd4c | git reset --hard 2fccd4c^ (on a normal repository)<br/>git reset --soft 2fccd4c^ (on a bare repository) |
| hg forget | git rm --cached (reference: stackoverflow) |
| hg export | git format-patch |
| hg import --no-commit some.patch | git apply some.patch |
| hg import some.patch | git am some.patch |
| hg out | git fetch && git log origin/<branch>..HEAD<br/>git log @{push}.. (version nueva)<br/>git fetch && git log FETCH_HEAD..<branch> (MAL) |
| hg in | git fetch && git log ..origin/master<br/>git fetch && git log master..FETCH_HEAD |
| hg update tip | git checkout HEAD # or this: "git checkout master", or "git merge FETCH_HEAD", depending on what you did before this |
| hg update -C | git checkout -f |
| hg update some.branch | git checkout some.branch <br/># Note that "git branch some.branch" is not the same as this. |
| hg up --date 2014-01-01 | git checkout \`git rev-list -n 1 --before="2014-01-01" master\` |
| hg qimport | stg something (A separate patch manager extension is probably not necessary in git -- normal workflow combined with git rebase -i should cover your needs) |
| hg qpush | (see hg qimport) |
| hg qpop | (see hg qimport) |
| hg qimport -r tip | ? |
| hg qnew -f some.patch | ? |
| hg resolve -a -m | git add -u |
| hg root | git rev-parse --show-toplevel |
| hg log -G (old way: hg glog) | git log --graph --all --decorate # or: git log --graph --all; |
| hg verify | git fsck |
| hg branches | git branch -a |
| hg branch | git rev-parse --abbrev-ref HEAD |
| hg rollback | git reset HEAD~ |
| hg backout | git revert |
| hg backout <fichero> | git checkout HEAD~ -- <fichero><br/>lo deja como staged |
| hg resolve -l | git diff --name-only --diff-filter=U |
| Mostrar cambios del stage | git diff —staged |
| hg diff -r tip | git diff HEAD |
| hg revert <file> ( staged ) | git reset HEAD -- <file><br/>git reset <file><br/>git restore --staged <file> |
| hg commit -X file | git add -u<br/>git reset -- file |
| hg diff -c rev | git diff rev~ rev |
| hg rebase | Este metodo ramifica desde una rama origen y los commits pasan a ser de la NUEVA rama destino (faltaria probar que pasa con una rama existente). Curiosamente mantiene los SHA.<br/>git checkout -b newbranch # switch to a new branchgit branch -f master HEAD~3 # make master point to some older commit |
| hg rebase | mover una rama completa sobre otra, y luego hacer un merge (lo del merge no esta tan claro)<br/>git checkout originBranch<br/>git rebase destBranch<br/>git checkout destBranch<br/>git merge originBranch |
| (opcion B)<br/>hg rebase | git checkout <destbranch><br/># Bring the commits here<br/>git merge <srcbranch><br/>git checkout <srcbranch><br/># Move <srcbranch> back by N commits.<br/>git reset --keep HEAD~<N><br/>git checkout<destbranch><br/>The --keep option preserves any uncommitted changes that you might have in unrelated files, or aborts if those changes would have to be overwritten -- similarly to what git checkout does. If it aborts, git stash your changes and retry, or use --hard to lose the changes |
| ( solo 1 commit )<br/>hg rebase -d <src> -b <dst> | # CUIDADO, NO ACABA DE FUNCIONAR BIEN<br/>git rebase --onto <dst> <src>~1 <src><br/># quitamos los commits de la rama src<br/>git co src<br/>git reset --hard src@{2}<br/># ojo: rebase mantiene la rama, solo cambia la base. |
| hg revert fichero (local) | git checkout -- fichero |
| hg revert fichero -r <hash> | git checkout <hash> fichero |
| hg revert (local) | git checkout |
| hg revert (staged) | git reset |
| hg purge | git clean -fd |
| hg revert --all | git reset --hard |
| hg serve | git daemon --reuseaddr --base-path=. --export-all --verbose --enable=receive-pack |
| hg log fichero | git log -- fichero |
| hg graft <commit> | git cherry-pick <commit> |
| hg commit --close-branch | # delete local branch<br/>git branch -d <branch-name><br/># then<br/># delete remote branch (NB the colon)<br/>git push origin :<branch-name><br/># also<br/># remove remote tracking branches that no longer <br/>exist<br/>git fetch -p |
| hg log -b <branch-name> | git reflog show <branch-name> |
| hg up -C | git checkout -f |
| hg shelve | git stash [push] |
| hg unshelve | git stash pop |
| hg push --new-branch | git push origin <branch-name> -u<br/>git push --set-upstream origin <branch-name> |
| hg push -b <branch> | git checkout <branch/feature> (opcional)<br/>git push origin <branch/feature> |
| hg log -l<num> | git log -n<num> |
| hg log -r <rev> | git show --name-only <rev> |
| hg log --keyword <text> | git log --grep <text> |
| hg blame -r <rev> <file> | git blame <rev>^ -- <file> |
| git diff --exclude folder/file.h | git diff -- . ":(exclude)folder/file.h" |


### Git configuration sample file with useful aliases `~/.gitconfig`

```
[user]
	name = MY Full Name
	email = johndoo@samplesite.com
[core]
	editor = '/path/to/editor' -multiInst -nosession
	autocrlf = true
	pager = less --raw-control-chars

[filter "lfs"]
	clean = git-lfs clean -- %f
	smudge = git-lfs smudge -- %f
	process = git-lfs filter-process
	required = true
[credential]
	helper = manager
[merge]
	tool = kdiff3
[diff]
	guitool = winmerge
[pull]
	rebase = false
[fetch]
	prune = false
[rebase]
	autoStash = false
[mergetool "kdiff3"]
	path = /path/to/kdiff3
[difftool "winmerge"]
	path = /path/to/WinMerge/winmergeu
	cmd = /path/to/WinMerge/winmergeu -e -u \"$LOCAL\" \"$REMOTE\"
[alias]
	ci = commit
	st = status
	co = checkout
	br = branch
	bra = branch -a
	ls = log --pretty=format:"%C(yellow)%h%Cred%d\\ %Creset%s%C(cyan)	\\ [%cn]" --decorate
	ll = log --pretty=format:"%C(yellow)%h%Cred%d\\ %Creset%s%C(cyan)\\ [%cn]" --decorate --numstat
	glog = log --graph --all --decorate
	glog2 = log --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%ae>%Creset' --abbrev-commit
	diffs = diff --staged
    	unstage = reset --soft HEAD^
	rollback = reset HEAD~
	purge = clean -fd
	alias = ! git config --get-regexp ^alias\\. | sed -e s/^alias\\.// -e s/\\ /\\ =\\ /
	out = !git fetch && git log FETCH_HEAD..
	in = !git fetch && git log ..FETCH_HEAD
```