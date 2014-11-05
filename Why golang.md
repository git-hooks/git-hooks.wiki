I am an frontend developer and familiar with Javascript, original [git-hooks](https://github.com/icefox/git-hooks) was written with bash, why I decide to rewrite it using golang?

The reason why I abandon Javascript is, I don't want [git-hooks](https://github.com/git-hooks/git-hooks) depend on any tools like Node It should work in any machine without any precondition. Implement it as Node.js module will require user machine install Node.js first.

I rewrite it from bash because the bash implementation is a little bit too slowly, and more importantly, future [git-hooks](https://github.com/git-hooks/git-hooks) may contain centry registry to handle contrib hooks registe, download and install. With bash, it will be disaster to implement all this.

Of course I can rewrite it using c or c++, but I want to try golang out. Golang have a better ecosystem, with c I will googling libraries and download it to use it, and I hate this.