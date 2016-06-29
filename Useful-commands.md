## Convert all Java files recursively in a directory to use 4 spaces instead of a tab
```bash
find . -type f -name *.java -exec bash -c 'expand -t 4 {} > /tmp/stuff;mv /tmp/stuff {}' \;
```