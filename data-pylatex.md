
- pylatex
  - https://jeltef.github.io/PyLaTeX/current/examples.html
- LaTeX Error: File `lastpage.sty'
- https://stackoverflow.com/questions/1390828/how-do-i-install-a-latex-sty-file-on-osx
- sudo tlmgr install lastpage
- sudo tlmgr install lastpage
- sudo tlmgr update --self
- Multiple Document
```
https://www.andrewvillazon.com/multi-file-latex-document-pylatex/
```


##### Href 

- https://stackoverflow.com/questions/57059457/python-pylatex-hyperlink-to-a-url

```
# https://stackoverflow.com/questions/57059457/python-pylatex-hyperlink-to-a-url
from pylatex import Document, Hyperref, Package
from pylatex.utils import escape_latex, NoEscape

def hyperlink(url,text):
    text = escape_latex(text)
    return NoEscape(r'\href{' + url + '}{' + text + '}')

doc = Document()
doc.packages.append(Package('hyperref'))
doc.append("Example text a link should go ")
# i was hoping the hyperlink would work like i'm showing below
doc.append(hyperlink("https://jeltef.github.io/PyLaTeX", "here"))
doc.generate_pdf("Example_document", clean_tex=False)
```