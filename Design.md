# Ave Design

## Material Design
Ave is designed based on Google's Material Design guidelines, and so any design changes should, where possible, adhere to those guidelines. However, it is acceptable to stray from them in cases where readability is inhibited by some requirements of the guidelines (such as in the case of cards being 4px apart from each other), and an alternative solution can be designed which still mostly adheres to Material Design.

## Designing
Ave's user interface is built via HTML and CSS, with JavaScript to tweak elements.

For the client, there is:
- A top header, which contains both the server IP and port number, along with the list of channel "tabs", as available in Google [MDL](http://getmdl.io)
- A tab content page

Within the tab content page, there are two divs (`flex`):
- A `chatlog` div, which holds message divs, which in turn hold metadata (which should be lighter in colour) and the message contents. Message divs should be styled as MD cards.
- A command or userlist div, which will either allow commands on users (such as WHOIS) to be used, or to list the users in a channel (including operators), and enable searching of those users.