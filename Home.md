# -*- coding: utf-8 -*-
"""
Created on Thu Jun 23 21:49:24 2016

@author: deba1
"""
import difflib
import re

_styles="""
h1 {
    font-size: 30px;
    color: #000;
    text-transform: uppercase;
    font-weight: 300;
    text-align: center;
    margin-bottom: 15px;
}
table {
    margin-left: 50px;
    margin-top: 30px;
    width: auto;
    table-layout: auto;
    border: 1px solid #6A5ACD;
    border-collapse: collapse;
}
.tbl-header {
    background-color: rgba(255, 255, 255, 0.3);
}
.tbl-content {
    height: 100px;
    overflow-x: auto;
    margin-top: 0px;
    border: solid 1px rgba(195, 183, 182, 0.5);
}
th {
    padding: 5px 5px;
    text-align: left;
    font-weight: 500;
    font-size: 12px;
    color: #000;
    text-transform: uppercase;
}
td {
    padding: 5px;
    text-align: left;
    vertical-align: middle;
    font-weight: 300;
    font-size: 12px;
    color: #000;
    border: solid 1px #6A5ACD;
}
.diff_chg1 {
    background-color: #FCFBAC;
}
.diff_chg {
    font-size: 12px;
    color: black;
    background-color: #FAF466;
}
.diff_add {
    background-color: #86E895;
}
.diff_sub {
    text-decoration: line-through;
    color: #F75842;
    background-color: F75842;
}
body {
    background: linear-gradient(to right, #e8f3fc, #a8ccf5);
    color: red;
    font-family: 'Roboto', sans-serif;
}
section {
    margin: 20px;
}
"""
_table_template = """
    <table cellspacing="0" cellpadding="0">        
    %(header_row)s
    <tbody>
    %(data_rows)s        
    </tbody>
    </table>"""

with open('file01.txt','r') as fl: file01_line = sorted(fl.readlines())
with open('file02.txt','r') as fl: file02_line = sorted(fl.readlines())

d = difflib.HtmlDiff()
d._styles = _styles
d._legend = ""
d._table_template = _table_template

htmlout = d.make_file(file01_line,file02_line)

htmlout=re.sub(r'<td class="diff_next".*?</td>','',htmlout)

htmlout=re.sub(r'<td (.+?)>','<td>',htmlout)
htmlout_t=""
for lout in htmlout.splitlines():  
    print(lout)
    if re.search(r'diff_chg',lout): 
        print('chg')
        xx=re.sub(r'<tr>','<tr><td><span class="diff_chg">upd</span></td>',lout)
        htmlout_t=htmlout_t+xx
        print(xx)
    elif re.search(r'diff_add',lout): 
        print('add')
        htmlout_t=htmlout_t+re.sub(r'<tr>','<tr><td><span class="diff_add">add</span></td>',lout)
    elif re.search(r'diff_sub',lout): 
        print('sub')
        htmlout_t=htmlout_t+re.sub(r'<tr>','<tr><td><span class="diff_sub">del</span></td>',lout)
    else: 
        print('none')
        htmlout_t = htmlout_t+re.sub(r'<tr>','<tr><td><span>non</span></td>',lout)

with open('htmlout.html','w') as fl:
    fl.write(htmlout_t)
