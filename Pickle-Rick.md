Pickle Rick
“This Rick and Morty-themed challenge requires you to exploit a web server and find three ingredients to help Rick make his potion and transform himself back into a human from a pickle.”

I added the ip address of the room “10.10.58.218” into /etc/hosts as picklerick_thm

Visiting the ip address on the browser leads to a page with the following information

By inspecting the page source we can notice that there’s a username that has been left in as a comment: Setting down R1ckRul3s into my notepad for future reference.

Using gobuster to search for directories I found new accessible addresses, such as the /assets page & robots.txt I used the big.txt from dirb to find these pages.


Navigating to http://picklerick_thm/robots.txt enabled me to find this weird sentence: Wubbalubbadubdub Might end up being relevant so added it to my notes.

Assets index itself enabled me to find some different images, and made me think that there’s a possibility for further enumeration through gobuster. I decided to give it another go via using different directory text files.

`gobuster dir -w /usr/share/wordlists/seclists/Discovery/Web-Content/PHP.fuzz.txt -u http://picklerick_thm/` provided me with /login.php address.


I put the /login.php after the ip address of the server and got a login page as an end result.
Remembering that we found the username R1ckRul3s, I set it as a username. For password I inserted the “Wubbalubbadubdub” we found from robots.txt

We got in and now looking at a command panel

Writing ls -la gives us with few results. Let’s see what is the Sup3rS3cretPickl3Ingred.txt next. Initially I tried to use cat, which is traditional for reading text files in any linux based systems, however…

Using cat is not supported.
Instead by using less to read the text file, as an end result I received the first ingredient

Executing “whoami” the portal told me I’m www-data. This meant the execution permissions would have been limited. As we’re clearly browsing the browser structure through a php script, there had to be a way to pull a reverse shell from the webserver to the attacker pc, and then become root by running commands I could not run through the script. Time to do some googling.

There’s a page called https://www.revshells.com/ which I suggest for you to bookmark in your browser for future reference. I chose the PHP proc_open as my thing to paste into the portals execution.



I set up a listener on port 4444 with netcat