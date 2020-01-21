# AOuth

## What is OAuth?
OAuth, at its simplest is a form of user authentication. It can be seen used in cross-site authentication. One of the most common uses I come across is signing into sites that are not google, with my google credentials. 

## How Does it Work?
It works with a series of handshakes. In the reading it shows a step by step walkthrough of its process.

1. It creates a dialog, with options to login using credentials of other sites. 
2. The user selects, and in turn, grants permissions for the site to use the credentials of the site you selected
3. The site you've selected to login in with contacts the application you're attempting to log into with a single-use code.
4. The site you're logging into responds with the code and requests a token.
5. When the site you're logging into receives the token it grants you access.