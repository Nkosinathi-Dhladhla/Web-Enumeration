# Web-Enumeration
The first step when doing a ctf is collecting information about the Subdomains, Subdirectories, Webpages, and Parameters. One of the best tools to use out there is FLUFF (Fuzz Faster U Fool) I think its a linux command

## Fuzzing the Backend Language
- When enumerating the web server the first thing you want to find out is what backend language the web app is using. This can be done through extension fuzzing.
- For Kali Linux use web-extension.txt which is located at /usr/share/wordlists/seclists/Discovery/web-extensions.txt. To run the wordlist use the command: ffuf -w /usr/share/wordlists/seclists/Discovery/web-extensions.txt:FUZZ -u 'http:linkyouwanttotest.com/indexFUZZ' -ic
- Note that if you do not know the file name such as index then use -u 'http://example.com/FUZZ'
- After running the command, check which language in the application was successful using the HTTP status code. If a language is successful then that means that the application uses that language as a web extension

## Fuzzing Subdirectories and Web Pages
- This means that you are trying to discover different subdirectories and pages that exist on the web
- Before running any commands it is important to know some wordlists that contain popular web page names we can discover. A lot of useful word lists can be found under /usr/share/wordlists/seclists/Discovery/Web-Content/ and /usr/share/wordlists/dirb

### Notable directories to use:
- directory-list-2.3-small.txt
- directory-list-2.3-medium.txt
- directory-list-2.3-big.txt
- E.g: ffuf -w /usr/share/wordlists/seclists/Discovery/Web-Content/directory-list-2.3-small.txt:FUZZ -u 'http://link.com/FUZZ.php' -ic **side note. You dont always have to add .php after FUZZ because you might miss important results. And you can test an IP address in the link. This is why it is important to start by finding the web extension as we did in step one, so that when you do this step you can test it with the web extension (in this case .php) and without the web extension
  
### Common wordlists:
- usr/share/wordlists/dirb/big.txt
- usr/share/wordlists/dirb/common.txt
- usr/share/wordlists/dirb/small.txt

- you could use the following example: -w /usr/share/wordlists/dirb/common.txt:FUZZ -u ‘http://10.112.191.229/FUZZ -e .html,.php,.txt,.js

## Recursive Fuzzing
- If we are dealing with a web application with multiple subdirectories and multiple pages in the subdirectories, we can use the recursion flag to recursively fuzz those discovered subdirectories for more pages. In simpler terms, recursion means after finding a directory, automatically scan inside that directory for more directories and files.
- Recursion depth tells the tool how many levels deep it is allowed to keep scanning in the directory
- e.g: ffuf -w /usr/share/wordlists/seclists/Discovery/Web-Content/directory-list-2.3-small.txt:FUZZ -u 'http://link.com/FUZZ.php' -ic -recursion -recursion-depth 1 -e .php

## Subdomain Fuzzing
- Subdomain fuzzing is the process of discovering hidden subdomains of a website by trying many possible names from a wordlist. Sometimes organizations forget to remove old or development subdomains, and those can contain interesting or vulnerable applications. In simpler terms, subdomain is looking for other websites or service that belongs to the same main domain. Subdomain fuzzing should only be used for external penetration tests or bug bounties not for ctfs
- use the following wordlist for subdomain fuzzing: /usr/share/wordlists/seclists/Discovery/DNS/
- To find the list of .txt's to use type ls /usr/share/wordlists/seclists/Discovery/DNS/
- E.g: ffuf -w /usr/share/wordlists/seclists/Discovery/DNS/subdomains-top1million-5000.txt:FUZZ -u https://FUZZ.link.com/

## VHost Fuzzing
- VHosts are similar to subdomains except they don't require a public DNS record for us to enumerate them. VHost is the process of discovering hidden virtual hosts on a web server. They are typically hosted on the same IP address so these can be found in ctf's.
- For this you use the same wordlist as the subdomain one (/usr/share/wordlists/seclists/Discovery/DNS/) but the command is different
- E.g: ffuf -w /usr/share/wordlists/seclists/Discovery/DNS/subdomains-top1million-5000.txt:FUZZ -u 'https://FUZZ.link.com/' -H 'Host: FUZZ.cyberryan.local' -fs xxx (Please note that the host is the main domain in the URL, look at the one you learned in TryHackMe in your HTTP notes for the URL). The -fs is used to filter out false positives with specific file size. To find the file size start by running this command: ffuf -w /usr/share/wordlists/seclists/Discovery/DNS/subdomains-top1million-5000.txt:FUZZ -u 'https://FUZZ.link.com/' -H 'Host: FUZZ.cyberryan.local'
- After finding the size you can then add the fs: ffuf -w /usr/share/wordlists/seclists/Discovery/DNS/subdomains-top1million-5000.txt:FUZZ -u 'https://FUZZ.link.com/' -H 'Host: FUZZ.cyberryan.local' -fs 129
- If you are doing a ctf and you discovered a VHost you should add it to our /etc/host file
- Start by opening the etc host file. Open the website you see by adding the vHost subdomain behind the link. So if the subdomain is starwars then you can say starwars.cyberryan.local

## Parameter Fuzzing 
- Parameter Fuzzing is just another type of fuzzing except instead of guessing directories or subdomains, you are guessing HTTP parameters

### GET Parameter
- GET Parameter is usually tied to user input
- For this you can use the names.txt wordlist. E.g: ffuf -w /usr/share/wordlists/seclists/Discovery/Web-Content/burp-parameter-names/txt:FUZZ -u 'http:link/search.php?FUZZ=key' -fs xxx (Again for fs you should only add it after running the command without it. EG: ffuf -w /usr/share/wordlists/seclists/Discovery/Web-Content/burp-parameter-names/txt:FUZZ -u 'http:link/search.php?FUZZ=key' If it returns an fs of 93 then its gonna be ffuf -w /usr/share/wordlists/seclists/Discovery/Web-Content/burp-parameter-names/txt:FUZZ -u 'http:link/search.php?FUZZ=key' -fs 93
- Use the results in the search bar. After finding the GET Parameter we can try and look for specific values for that parameter that may make the web app behave differently: for i in $(seq 1 1000); do echo $i >> numbers.txt; done
- ffuf -w numbers.txt:FUZZ -u http://cyberryan.local/search.php?secret=FUZZ
- ffuf -w numbers.txt:FUZZ -u http://cyberryan.local/search.php?secret=FUZZ fs 120

## POST Parameter Fuzzing
ffuf -w /usr/share/wordlists/seclists/Discovery/web-Content/burp-parameter-names.txt:FUZZ -u 'http://link/login.php' -x POST -d 'FUZZ=key' -H 'Content-Type: application/x-www-form-urlencoded' -fs xxx
