Why do I write [git-hooks](https://github.com/git-hooks/git-hooks) in Go? Original [icefox/git-hooks](https://github.com/icefox/git-hooks) is written in bash, why do I decide to rewrite it using Go?

I abandon bash partly because it offers less than desirable performance, but more importantly, The [git-hooks](https://github.com/git-hooks/git-hooks) I have in mind contains a central registry, handling contrib hooks registeration, distribution and installation. These are pretty hard to implement in bash alone.

As a front-end developer I am quite familiar with JavaScript. The reason why I choose not to use JavaScript is that git-hooks should be less dependent. With very simple setups, it could work in any machine, not just on front-end environment. If implemented in as Node.js, git-hooks would require user to have Node.js installed in the first place.

Alternatively, I could rewrite it using C or C++, but I want to give Go a try. Go has a better ecosystem. With C I have to manually download libraries then manage them, which is not really productive.

In the end, as you can see, I think programming in Go is a lot easier than C, albeit a bit harder than in JavaScript.