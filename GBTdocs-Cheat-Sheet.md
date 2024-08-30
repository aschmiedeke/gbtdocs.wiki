This page holds information for editing RST files. This page is not complete, but may be used as a starting point for commonly asked questions. If you have instructions that are helpful to you, but cannot be found here, please let Anika know and I'll add the information here.


# Resources
   * 



# Formatting

## Heading sizes

* Note: The heading over- and underlines have to be as long as the text of the heading.
* Put a blank line before and after the heading


H1 
```
**********
Heading H1
**********
```

H2
```
Heading H2
==========
```

H3
```
Heading H3
----------
```

H4
```
Heading H4
^^^^^^^^^^
```

H5
```
Heading H6
''''''''''
```

## Lists

* Ordered list: `#.`
* Unordered list: `* `

* lists within lists are explained here: [https://sublime-and-sphinx-guide.readthedocs.io/en/latest/lists.html](https://sublime-and-sphinx-guide.readthedocs.io/en/latest/lists.html)


## Code

* Single "in-line": `\```
* Code-block:

````
```
Your code goes here
```
````
* Code-block using admonitions
```
.. code-block:: python
    :linenos:
    
     Add your code here
```

* Load code from a script again using an admonition
```
.. literalinclude:: scripts/<script_name>.py
    :language: python
    :lines: 29-37
    :linenos:
```

