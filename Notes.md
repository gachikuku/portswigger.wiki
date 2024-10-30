Tools:
- `ghauri` (possibly better than sqlmap)

Tomnomnom's one liner for github repo secrets:
-   ```sh
    { find .git/objects/pack/ -name "*.idx"|while read i;do git show-index < "$i"|awk '{print $2}';done;find .git/objects/ -type f|grep -v '/pack/'|awk -F'/' '{print $(NF-1)$NF}'; }|while read o;do git cat-file -p $o;done|grep -E 'pattern'
    ```

IRC > (discord) channels:
- https://www.ircdriven.com
- https://www.irchelp.org/
- https://github.com/sm00th/bitlbee-discord/
- https://www.hackint.org/faq
- https://old.reddit.com/r/onions/comments/11b0dmm/irc_solid_server_multiple_hidden_services_been_up/
- https://github.com/progval/matrix2051/tree/pantalaimon
    "f_  If you want to install it on your VPS be sure to not open ports M51 listens to to the public"
    "f_  M51 is not multiuser                                                                        "

mitmproxy > (burp, zap, caido) imo
- `set modify_headers /X/meow` (set X:meow header to any request)
- ~u .* & ~q (intercept all requests and not responses)
- https://quickref.me/mitmproxy.html
- Portswigger filter expression: ~u academy & !(~u resources | ~u image | ~u LabHeader | ~u favicon)

Split html into many lines: https://littleforest.co.uk/split-up-xml-or-html-elements-in-vim/
- :%s/></>\r</g (Use \r instead of \n for new line).

Mobile hacking set up:
- https://github.com/stulle123/kakaotalk_analysis/blob/main/doc/SETUP.md

Interisting Sites that do not have RSS feed and likely not to be updated.
- https://fravia.deadbsd.org/search.lores.eu/indexo.html

domxxswiki
- https://github.com/wisec/domxsswiki/wiki/location,-documentURI-and-URL-sources

Firefox plugins
- Foxyproxy (remember to turn no proxy in the firefox settings and set it up in HTTP no HTTPS!)


Commands:
- 
    ```sh
    cat request.txt | socat - openssl:www.bugbountytraining.com:443,commonname=www.bugbountytraining.com > test.html && open -a Firefox test.html
    ```
