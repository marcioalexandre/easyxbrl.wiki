Welcome to the easyxbrl wiki!

easyXBRL is a XBRL library for in-memory manipulation of the financial data. For using, you just have to inform the XBRL files you'd like to handle so, and use some methods. Below it's easy to understande how you can use it:

1.you have to import the easyXBRL library:

-------- python fragment --------------
import imp
easyxbrl = imp.load_compiled("easyxbrl", "easyxbrl.pyc")
---------------------------------------

2. you have to put in a list, the XBRL instance names.

-------- python fragment --------------
instances = []
instances.append("../xbrlfiles/fb/fb-20130331.xml")
instances.append("../xbrlfiles/fb/fb-20130630.xml")
instances.append("../xbrlfiles/fb/fb-20130930.xml")
instances.append("../xbrlfiles/fb/fb-20131231.xml")
# (...) there is no limit, but as more files as more processing time
---------------------------------------

2. you have to put in another list, the XBRL label file names.

-------- python fragment --------------
labels = []
labels.append("../xbrlfiles/fb/fb-20130331_lab.xml")
labels.append("../xbrlfiles/fb/fb-20130630_lab.xml")
labels.append("../xbrlfiles/fb/fb-20130930_lab.xml")
labels.append("../xbrlfiles/fb/fb-20131231_lab.xml")
# (...) If you want to know the element labels, you have to inform every label file is linked to xbrl instance (1st step), in the same sequence.
---------------------------------------

3. you can to instance the easyXBRL object, after that you can use the easyXBRL methods:

-------- python fragment --------------
ex = easyxbrl.easyxbrl()
# if you'd like to get the element labels, you have to put "yes" in the last argument.
listEle = ex.get_allElements(instances,labels,"yes") #"yes"/"no" with/out labels
---------------------------------------

4. For trying, easyXBRL has a printing method, which you can use:

-------- python fragment --------------
ex.get_printElements(listEle)
---------------------------------------

5. The output of the printing method is like (it's not possible to put all output, because it's more then 1000 elements with its labels:

-------- output fragment --------------
==================================================================
||||||||||||| Element |||||||||||||
File name: ../xbrlfiles/fb/fb-20131231.xml
Company: FACEBOOK INC
name: SellingAndMarketingExpense
value: 896000000
Unit: usd
Context: FD2012Q4YTD
Id:  Fact-146C044801D513DA4FE7298E99443B5F
Decimals:  -6
Label(s):
::::: Marketing and sales
::::: Lang: en-US
::::: Label: lab_us-gaap_SellingAndMarketingExpenseMember_2FCDBEB5B95402CC25DEFDD72AFF87A0
:::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
::::: Selling and Marketing Expense [Member]
::::: Lang: en-US
::::: Label: lab_us-gaap_SellingAndMarketingExpenseMember_2FCDBEB5B95402CC25DEFDD72AFF87A0
:::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
==================================================================
==================================================================
||||||||||||| Element |||||||||||||
File name: ../xbrlfiles/fb/fb-20131231.xml
Company: FACEBOOK INC
name: SellingAndMarketingExpense
value: 997000000
Unit: usd
Context: FD2013Q4YTD
Id:  Fact-E6155FA1AE069A684D1C298E9B1EDB44
Decimals:  -6
Label(s):
::::: Marketing and sales
::::: Lang: en-US
::::: Label: lab_us-gaap_SellingAndMarketingExpenseMember_2FCDBEB5B95402CC25DEFDD72AFF87A0
:::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
::::: Selling and Marketing Expense [Member]
::::: Lang: en-US
::::: Label: lab_us-gaap_SellingAndMarketingExpenseMember_2FCDBEB5B95402CC25DEFDD72AFF87A0
:::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
==================================================================
==================================================================
||||||||||||| Element |||||||||||||
File name: ../xbrlfiles/fb/fb-20131231.xml
Company: FACEBOOK INC
name: SellingAndMarketingExpense
value: 393000000
Unit: usd
Context: D2011Q4YTD
Id:  Fact-6B6CD59178AB44C98066298E9A514DFC
Decimals:  -6
Label(s):
::::: Marketing and sales
::::: Lang: en-US
::::: Label: lab_us-gaap_SellingAndMarketingExpenseMember_2FCDBEB5B95402CC25DEFDD72AFF87A0
:::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
::::: Selling and Marketing Expense [Member]
::::: Lang: en-US
::::: Label: lab_us-gaap_SellingAndMarketingExpenseMember_2FCDBEB5B95402CC25DEFDD72AFF87A0
:::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
==================================================================