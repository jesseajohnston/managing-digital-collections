---
title: Regex Lab Solutions (Lab 4a)
---

## Note

The following contains responses and explanations to the questions from the end of the lab [](/labs/lab-01-regex-python.ipynb), but it was assigned as Lab 4a in Canvas. 😵‍💫

## Explanations of Practice Questions

These are inspired in part from Al Sweigart, _Automate the Boring Stuff with Python_ (2015 version). Please answer the questions in a python notebook, which you add and commit to your Git repo for the course. Provide a link to location of the file.

1. What function do you use in Python to create a regex pattern?

    The function to create a regex is `re.compile()`, which is usually assigned to a variable for later reference.

1. What does the re `.search()` method return?

    The `.search()` will return the first match (then stops).

1. How can you display or return the strings that are matched? (The use of `group` can be a bit unexpected in the implementation of this python library.)

    The general way to do this is to assign a match function (like `.search()`, `.findall()`, or `.finditer()`) to a variable, then return the variable or print it. Any match object or match will return with `.group()`, which assumes "group 0", while `.groups()` will return None if the request had no groups, and a tuple of all the groups if there were groups.

1. The `findall()` method can return a list of strings or a list of tuples. Why would it return one or the other?

    The method will return a list of tuples if the requested regex used more than one group; if there is only one group, this will return a list of strings; with no groups, it returns the match.

1. The `finditer()` method allows you to loop through the match string and do something for each return. Write a block of code that searches the contents of the `mbox-short.txt` file to identify IP addresses, then writes each to file called `ip-addresses.txt`. Add the output file to your repo with the notebook.

    **Note: this question was not answerable with the available data in the repo; however, it did refer to data used in SI 676, at [this link](https://github.com/morskyjezek/si676-2024-data/blob/main/data/emails/mbox-short.txt).**
    Sample code might look something like:
    
    ```python
        import re
        import requests
        from pathlib import Path

        OUT = Path('..', 'output')
        OUT.mkdir(exist_ok=True)

        # use the "raw" URL, not the GitHub page URL
        url = 'https://raw.githubusercontent.com/morskyjezek/si676-2024-data/main/data/emails/mbox-short.txt'
        text = requests.get(url).text

        ip_regex = re.compile(r'\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}')

        with open(OUT / 'ip-addresses.txt', 'w') as f:
            for mo in ip_regex.finditer(text):
                f.write(mo.group() + '\n')
    ```
