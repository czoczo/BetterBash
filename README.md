<h1>
    <a href="https://betterbash.cz0.cz">
    <img src="webpage/frontend/public/banner.png">
    </a>
</h1>
  
  
## :sparkles: Features
-  **In just a few seconds, [customize BetterBash](https://betterbash.cz0.cz) to match your theme by changing the color scheme and the information displayed through the online WebUI!**
-  **Simple installation without dependencies or additional fonts.**
-  **Alt+c collapses the prompt to the line you type on, Alt+c draws the two-line frame back.**
-  Git status (if current directory inside git repository).
-  Rapid history search with up/down arrows based on current input.
-  Highlighted root user.
-  Unique host avatar based on hostname. Reduces the risk of terminal confusion, while running multiple SSH sessions.
-  Shows number of background processes if more than zero.
-  Line separating commands output.
-  Shows exit code if other than zero.
-  Date and time. Time changes color if exit code other than zero.
-  Duration of the previous command in seconds.
-  Current directory path.

# :point_right: Visit [betterbash.cz0.cz](https://betterbash.cz0.cz) for WebUI configurator! :point_left:

## Preview
<p align="center">
    <a href="https://betterbash.cz0.cz">
    <img src="./screenshot.png">
    </a>
</p>

### :star: Give a Star! 
If you find this project useful, **give it a star** to help it reach more users.

## :rocket: Install
Install the theme shown in the screenshot above using the commands below, or **go to
the [web configurator](https://betterbash.cz0.cz) and customize the look to match your taste!**

After downloading the scripts, these commands let you check them before running any of them!

with **git**
```
git clone -q --depth 1 --branch main https://github.com/czoczo/BetterBash ~/.bb && read -p"$(<~/.bb/q)" -n1 && [[ $REPLY == [Yy] ]] && . ~/.bb/prompt/bb.sh 1vN-z_5v_gAAA
```
with **curl**
```
mkdir -p ~/.bb && curl -sL https://betterbash.cz0.cz/bb.tgz | tar -C ~/.bb -xz && read -p"$(<~/.bb/q)" -n1 && [[ $REPLY == [Yy] ]] && . ~/.bb/prompt/bb.sh 1vN-z_5v_gAAA
```
with **wget**
```
mkdir -p ~/.bb && wget -q -O - https://betterbash.cz0.cz/bb.tgz | tar -C ~/.bb -xz && read -p"$(<~/.bb/q)" -n1 && [[ $REPLY == [Yy] ]] && . ~/.bb/prompt/bb.sh 1vN-z_5v_gAAA
```
with **openssl** (needs no git, curl or wget)
```
mkdir -p ~/.bb && printf 'GET /bb.tgz HTTP/1.1\r\nHost: betterbash.cz0.cz\r\nConnection: close\r\n\r\n' \
| openssl s_client -quiet -connect betterbash.cz0.cz:443 -servername betterbash.cz0.cz 2>/dev/null \
| sed '1,/^\r$/d' | tar -C ~/.bb -xz && read -p"$(<~/.bb/q)" -n1 && [[ $REPLY == [Yy] ]] && . ~/.bb/prompt/bb.sh 1vN-z_5v_gAAA
```

## :wrench: Uninstall
The uninstaller is installed with the prompt. To uninstall just run:
```
sh ~/.bb/removebb.sh
```

## :bar_chart: Star History

[![Star History Chart](https://api.star-history.com/svg?repos=czoczo/BetterBash&type=Date)](https://www.star-history.com/#czoczo/BetterBash&Date)


## License

GNU General Public License v3.0 or later

See [LICENSE](LICENSE) to see the full text.
