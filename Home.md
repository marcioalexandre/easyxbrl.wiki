![](https://marcioalexandre.files.wordpress.com/2015/09/easyxbrllogo_short.jpg)

[!easyXBRL Documentation](https://marcioalexandre.files.wordpress.com/2015/10/marciosilva_documentation_betaversion0-1.pdf)

easyXBRL is a python-based XBRL library which allows in-memory processing of financial data presented in native XML documents. 

This approach is very interesting for ETL (extract, tranform, load) processing, OLAP and Data Mining techniques, in which a high performance is a very important point. There are no limits for how you can use it, this library provides every financial data in memory (from XBRL taxonomy), and you can manipulate these data as you want, as easy as a object-oriented python class.

For using (through python project), you just have to inform the XBRL files you'd like to handle so, and use some easyXBRL methods. Below it's easy to understand how you can use it (please, pay attention to comments in the code):

[![](https://marcioalexandre.files.wordpress.com/2015/09/easyxbrl_screenshot1.jpg)](https://marcioalexandre.files.wordpress.com/2015/09/easyxbrl_screenshot1.jpg)

Above figure illustrates a output fragment in which it's not possible to show every element, because the XBRL files are very large, but the library ran over five Facebook XBRL instances and theirs Label linkbase, for finding the new labels to accounting elements, which are described in XBRL Schema (xsd file).

Following imagem, it is possible to see how you can load the native financial (XBRL) files through this library. The easyXBRL has a method for printing every XBRL data, however this method is just for python developers test the integration of his application with easyXBRL library.

[![](https://marcioalexandre.files.wordpress.com/2015/09/easyxbrl_code.jpg)](https://marcioalexandre.files.wordpress.com/2015/09/easyxbrl_code.jpg)
