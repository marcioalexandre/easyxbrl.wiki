![](https://marcioalexandre.files.wordpress.com/2015/09/easyxbrllogo_short.jpg)

$Documentation{ [ [easyXBRL0.1 ](https://marcioalexandre.files.wordpress.com/2015/10/marciosilva_documentation_betaversion0-1.pdf)] , [easyXBRL0.1.5 (soon)] }

easyXBRL is a python-based XBRL library which allows in-memory processing of financial data presented in native XML documents. 

This approach is very interesting for ETL (extract, tranform, load) processing, OLAP and Data Mining techniques, in which a high performance is a very important point. There are no limits for how you can use it, this library provides every financial data in memory (from XBRL taxonomy), and you can manipulate these data as you want, as easy as an object-oriented python class.

For using (through python project), you just have to inform the XBRL files you'd like to handle so, and use some easyXBRL methods, as folling link: https://github.com/marcioalexandre/easyxbrl/blob/master/sample/index.py.

Below it's easy to understand how you can work with easyXBRL:

![](https://marcioalexandre.files.wordpress.com/2015/10/easyxbrl_layer.jpg?w=320&h=446)

Above figure illustrates a output fragment in which it's not possible to show every element, because the XBRL files are very large, but the library ran over five Facebook XBRL instances and theirs Label linkbase, for finding the new labels to accounting elements, which are described in XBRL Schema (xsd file).

Following coding, it is possible to see how you can load the native financial (XBRL) files through this library. The easyXBRL has a method for printing every XBRL data, however this method is just for python developers test the integration of his application with easyXBRL library: https://github.com/marcioalexandre/easyxbrl/blob/master/sample/index.py

**XBRL Multidimensional data (in memory)**

These libraries return to computer memory a multidimensional data (following figure) based on XBRL data from native files. It is fundamental to know about the structure of these data for consuming them in your system. Then, jeasyXBRL returns a (or a list of) XBRL Instance, in which has all its elements. Each element has no one or many label linkbases.

![](https://marcioalexandre.files.wordpress.com/2015/10/easyxbrl015_jeasyxbrl02_data.jpg)