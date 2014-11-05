Why I write [git-hooks](https://github.com/git-hooks/git-hooks) with golang? I am an frontend developer and familiar with javascript. original version of [icefox/git-hooks](https://github.com/icefox/git-hooks) was written with bash, why I decide to rewrite it using golang?

The reason why I abandon javascript is, I don't want [git-hooks](https://github.com/git-hooks/git-hooks) depend on any tools like Node It should work in any machine without any precondition. Not just frontend developer will need git hooks to make their life easier. And implement it as Node.js module will require user machine to install Node.js first.

I rewrite it from bash because the bash implementation is a little bit too slowly, and more importantly, future [git-hooks](https://github.com/git-hooks/git-hooks) may contain centry registry to handle contrib hooks registe, download and install. With bash, it's hard to implement all this.

Of course I can rewrite it using c or c++, but I want to try golang out. Golang have a better ecosystem, with c I have to googling libraries and download before using it, and I hate this.

So, I am here, the result is I think programing with golang is a lot easier than c, through, a little bit harder than javascript.