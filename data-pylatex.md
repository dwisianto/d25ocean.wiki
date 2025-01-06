
- pylatex
  - https://jeltef.github.io/PyLaTeX/current/examples.html
- LaTeX Error: File `lastpage.sty'
- https://stackoverflow.com/questions/1390828/how-do-i-install-a-latex-sty-file-on-osx
- sudo tlmgr install lastpage
- sudo tlmgr install lastpage
- sudo tlmgr update --self
- Multiple Document
  - https://www.andrewvillazon.com/multi-file-latex-document-pylatex/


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



### MultiFile

- https://www.andrewvillazon.com/multi-file-latex-document-pylatex/

```

from pylatex import Command, Document, Section, Subsection
from pylatex.package import Package
from pylatex.utils import NoEscape


def setup_main_doc(main_doc):
    main_doc.packages.append(Package("blindtext"))
    main_doc.packages.append(Package("subfiles"))

    main_doc.preamble.append(Command("title", "Pylatex Subfile Demo"))
    main_doc.append(NoEscape("\maketitle"))

    with main_doc.create(Section("This Section comes from the Main Document")):
        main_doc.append(
            "I'm Deckard. Blade Runner. B Two sixty-three fifty-four. I'm filed and monitored."
        )


def setup_sub_doc(sub_doc):
    sub_doc.packages.append(Package("subfiles"))

    with sub_doc.create(Section("This Section comes from the Sub Document")):
        sub_doc.append(
            "You know that Voight-Kampff test of yours? Did you ever take that test yourself?"
        )

        with sub_doc.create(Subsection("And here is a Subsection")):
            sub_doc.append(Command(command="blindtext"))


if __name__ == "__main__":
    # 1. Generate Main Document
    main_doc = Document("article")
    setup_main_doc(main_doc)

    # 2. Then the Sub Document
    sub_doc = Document(
        documentclass="subfiles", document_options=[NoEscape("../main.tex")]
    )
    setup_sub_doc(sub_doc)

    # 3. Serialize. Sub Doc .tex file should exist first.
    sub_doc.generate_tex("sections/sub_doc")

    # 4. Add into the Main Document
    main_doc.append(
        Command(command="subfile", arguments=NoEscape("sections/sub_doc.tex"))
    )

    # 5. Finally, serialize the Main Document.
    main_doc.generate_pdf("main")
    main_doc.generate_tex("main")
```

### Panda DataFrame

```



# - https://tex.stackexchange.com/questions/501260/df-to-latex-table-width-pylatex

# Create a DataFrame
import pandas as pd
df = pd.DataFrame({'Name': ['John', 'Mary', 'Peter'],'Age': [20, 25, 30]})

# pl
from pylatex import Document, Section, Table, 
from pylatex import Package as pyl_Package
from pylatex import Command as pl_Command
from pylatex.utils import NoEscape as pl_NoEscape


# Create a LaTeX document
doc = Document()
doc.packages.append(pyl_Package('booktabs'))
doc.packages.append(pyl_Package('hyperref'))


# Add a section
with doc.create(Section('Pandas DataFrame')):
    # Create a table
    with doc.create(Table(position='h!')) as table:
        # Add the DataFrame to the table
        table.add_caption('Example DataFrame')
        table.append(pl_Command('centering'))
        table.append(pl_NoEscape(df.to_latex(index=False)))

# Generate the LaTeX file
doc.generate_pdf('dataframe_table', clean_tex=True)

```

### Matplotlib


```

from pylatex import Document, Figure, NoEscape, Section

import matplotlib
matplotlib.use("Agg")  # Not to use X server. For TravisCI.
import matplotlib.pyplot as plt  # noqa


def main(fname, width, *args, **kwargs):
    geometry_options = {"right": "2cm", "left": "2cm"}
    doc = Document(fname, geometry_options=geometry_options)

    doc.append("Introduction.")

    with doc.create(Section("I am a section")):
        doc.append("Take a look at this beautiful plot:")

        with doc.create(Figure(position="htbp")) as plot:
            plot.add_plot(width=NoEscape(width), *args, **kwargs)
            plot.add_caption("I am a caption.")

        doc.append("Created using matplotlib.")

    doc.append("Conclusion.")

    doc.generate_pdf(clean_tex=False)


if __name__ == "__main__":
    x = [0, 1, 2, 3, 4, 5, 6]
    y = [15, 2, 7, 1, 5, 6, 9]

    plt.plot(x, y)

    main("matplotlib_ex-dpi", r"1\textwidth", dpi=300)
    main("matplotlib_ex-facecolor", r"0.5\textwidth", facecolor="b")
```


```
from pylatex import Document, Figure, NoEscape, Section
import pandas as pd

import matplotlib
matplotlib.use("Agg")  # Not to use X server. For TravisCI.
import matplotlib.pyplot as plt  # noqa

fname='abc'
geometry_options = {"right": "2cm", "left": "2cm"}
doc = Document(fname, geometry_options=geometry_options)

doc.append("Introduction.")

with doc.create(Section("I am a section")):
    doc.append("Take a look at this beautiful plot:")

    with doc.create(Figure(position="htbp")) as plot:

        dd={'x':[0, 1, 2, 3, 4, 5, 6],'y':[15, 2, 7, 1, 5, 6, 9]}
        df=pd.DataFrame(dd)
        #df.plot(title='xyz')
        #plt.show()
        plt.plot(df.x.to_list(), df.y.to_list() )
        plot.add_plot(width=NoEscape(r"1\textwidth"), dpi=300)
        plot.add_caption("I am a caption.")

    doc.append("Created using matplotlib.")

doc.append("Conclusion.")

doc.generate_pdf(clean_tex=False)
```