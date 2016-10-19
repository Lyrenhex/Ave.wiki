![Ave IRC][1]  
## What is Ave?
Ave is a free (as per the FSF definition) internet relay chat client with the intent to provide a more modern, material design user interface to the IRC chat system. Traditionally, IRC has often been mostly operated via the use of commands, usually of the form `/<command> <parameters>`.

This, however, is flawed logic within the 21st Century, for many modern users are beginning to grow up with almost all of their tasks on a computer having a graphical user interface attached to it; in fact, almost every operating system (including Linux) has a fairly advanced user interface input system. Therefore, IRC’s archaic command syntax is out of place within the modern era, which likely contributes to IRC’s current lack of popularity (despite being one of the few open-source communication methods).

As a combatant to this issue, Ave is designed not to support commands input into the input field. Ave aims to work almost all IRC commands intuitively into the user interface, providing a clearer and more understandable experience for less-technical users (whilst preferably still retaining merit within the more advanced IRC communities.)

### IRC Specification
Ave intends, naturally, to conform to the IRC specification where possible. Having said that, however, it is an unrealistic expectation to hope that the entire IRC spec can be conformed to, especially when many IRC servers (including Freenode) violate the Specification’s rules (such as by supporting nicknames of a longer length than 9 characters). In the interest of supporting these server’s features, Ave will serve to attempt to find a neutral ground between specification rules and common IRC practice (with less emphasis on spec rules; complete support for the major IRC servers is Ave’s priority in circumstances in which the spec and reality contradict).

## What are Ave's primary goals?
- To create a fairly complete IRC client based upon the Electron framework.
- To introduce a clean, intuitive, complete user interface to IRC based on Google's Material Design.
- To use the values of free software to encourage and support collaborative efforts.

## Contributing
Ave is open to both collaboration and contributions. Whilst no particular rules for contributions are enforced, there are a few recommendations that you are advised to follow, for the sake of consistent code and design.

Code contributions are welcome, and many pull requests would likely be eligible for acceptance. Furthermore, repository work (such as wiki expansion) is welcome, and development of Issues is also appreciated.

For more particular information, please see the [[Contributing]] page.

## Contact and Further Support
For general information, it is advised to check this wiki for information pertaining to Ave and its functions. However, we also operate the `#ave-irc` channel on `irc.freenode.net` for discussions related to Ave and handling support requests.

For other support, or if you'd rather not use IRC (though I'm not sure why, since that's what Ave is built around), please feel free to open a new issue on GitHub.

**For assistance with _developing_ Ave, you are advised to read the [[Developing]] page.**  
**For assistance with _running or using_ Ave, you are advised to read the [[Getting Started]] page.**

[1]: https://raw.githubusercontent.com/Scratso/Ave/master/app/res/img/logo.png