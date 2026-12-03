用 rebase 把杂乱提交整理成一条直线

很多人问我怎么把一堆"fix typo""再改一下"的提交收拾干净。我刚开始工作时也被 rebase 坑过，一次误操作把三天的工作弄丢了，所以下面这些注意事项都是有代价换来的。

前提很重要：只在自己的分支上 rebase。已经推送并被别人拉取过的分支不要改写历史，否则同事的本地仓库会和你对不上。

第一步，确认工作区干净。git status 不能有未提交的改动，有的话先 commit 或者 stash。

第二步，先同步主干。执行 git fetch origin，再执行 git rebase origin/main。这一步会把你的提交"摘下来"，重新接到最新的 main 后面。

第三步，处理冲突。每个冲突文件改完后 git add，然后 git rebase --continue；想放弃就 git rebase --abort，会回到 rebase 之前的状态。

第四步，合并多个琐碎提交。git rebase -i HEAD~5 会打开交互界面，把要合并的提交前面的 pick 改成 squash 或 fixup：squash 会保留提交信息让你编辑，fixup 直接丢弃被合并提交的信息。reword 只改提交信息，不动内容。

需要注意：rebase 会重写提交哈希。本地和远端的"同一个提交"在 rebase 之后其实是两个不同的对象，这就是为什么不能对别人的分支随便 rebase。

如果 rebase 过程中误删了提交，可以用 git reflog 找回。reflog 记录了 HEAD 的每一次移动，找到 rebase 之前的哈希，git reset --hard 回去即可。

另一个常见坑：git pull 默认可能产生一个 merge 提交，用 git pull --rebase 可以避免；也可以在配置里设 pull.rebase true，一劳永逸。

还有一点要说清楚：rebase 不是必须的。团队如果习惯 merge，一路 merge 也完全没问题，最重要的是团队内部统一。历史上很多团队两种都用，结果反而更乱。

最后，rebase 之后推送要用 git push --force-with-lease，不要用 --force。前者会在远端存在你不知道的新提交时拒绝推送，给你一次重新检查的机会。
