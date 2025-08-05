# project_path [![alt text][1]](./README.md)
<!-- Link sign - Don't Found a better way :-( - You know a better method? - send me a email -->
[1]: ./img/link_symbol.svg

find ./ -name "*.md" -exec grep  -n "&nbsp" {} \; -print| grep -v "vscode.*" >/tmp/bb2.txt
