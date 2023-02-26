Hotkey to screenshot : (F)+Y
Screenshot will be saved in `/userdata/screenshots`

Source:
https://retropie.org.uk/docs/Take-and-Scrape-Your-Own-Screenshots/

edit: /usr/bin/anbernic-screenshot
```
#!/bin/sh

mkdir -p /userdata/screenshots || exit 1

FILE=/userdata/screenshots/screenshot-$(date +%Y-%m-%d_%Hh%M%S).pbm
fbdump > "${FILE}" 2>/dev/null || exit 1
echo "${FILE}"
```
