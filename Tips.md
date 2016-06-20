    tips_python.otl
    Intro
    	Various tips on writing, running, using, and troubleshooting Python code.
    Find help about "module.py" or keyword by using the python or ipython interpreter.
    	help()
    		Enters online help utility; shows the 'help> ' prompt.
    		Try these cmds: keywords, modules, or topics.
    		quit  # To return to the Python interpreter w/ prompt '>>> '.
    	import module
    	help(module)
    	dir(module)  # List of all names in current scope
    	help('keywords')  # eg, help('assert')
    	dir('keyword')
    	See web site: docs.python.org and specify v2 or v3 & search for a term.
    	howdoi, install this Python tool via pip.
    		Make queries to stackoverflow.com from cmd line.
    		howdoi make a python class
    		howdoi -n3 -a python for a perl programmer
    			-n3: Show 3 answers.
    			-a:  Show all text of an answer, including link to SO.com
    		Avoid going through a graphical browser.
    		Good for seeing syntax for rarely-used commands.
    docstring, pydoc, doctest, epydoc, sphinx.
    	Write a docstring for each function.
    		Start w/ a 1-line summary inside three double-quotes.
    		Add detailed lines if needed.
    	See pep 257; 256, 258; search for others, python.org/dev/peps/.
    	pydoc ./calc_work_time.py  # See man page built by the tool from docstrings & more.
    		Also look into epydoc, sphinx-doc.org, & others.
    	See doctest for running tests embedded in docstrings.
    		https://docs.python.org/2/library/doctest.html#module-doctest
    		That page has a lengthy example that looks clear.
    python & ipython interactive shells; prompt is ">>>" for python, "In [N]" for ipython.
    	ipython may be more advanced.
    	ipython allows longer lines to be pasted, by default; python may be limited to 72-column width.
    		TBD: How to configure settings for these shells?
    		See man ipython: Use 'ipython locate' to find it: mine is at ~/.ipython.
    	ipython may have better UI features like cmd line history
    pylint & other source code checkers, to use outside pycharm.
    	acs lint | egrep -i python
    		On Debian: use apt-cache search for lint, & filter on python.
    	pylint, prospector, pyflakes, pep8.
    		CLI tools to analyze py code: ID warnings, bad practices, problems.
    		Found some web notes comparing these at stackoverflow.
    		See also pages saved at my browser's bookmarks.
    		prospector combines o/p from several tools.
    	prospector: static analyzer tool.
    		Used it w/ calc_work_time.py & it reported four items w/ medium severity.
    			strictness = high: reported 44 issues; got down to 40.
    			strictness = veryhigh: reported 66 issues.
    	pycharm: inspection tool.
    		R.click on the *.py program in the left Project panel.
    		See results in bottom window.
    		Probably similar to the CLI tools listed above.
    virtualenv for isolating development environments. Sun2015_1115_16:05 
    	Ref: See OLN:install.otl.
    	Ref: https://virtualenv.pypa.io/en/latest/
    		Ref: https://virtualenv.pypa.io/en/latest/reference.html?highlight=system-site-packages%20option#cmdoption--system-site-packages
    	virtualenv --system-site-packages env
    		Make new dir 'env' to hold the virt env files.
    		Got 2 errors when I ran virtualenv.
    		Soln: Use the virtualenv pkg from Python, not from Debian pkg repository.
    			pip install --upgrade virtualenv
    			Know the +/- points of both approaches.
    	env/bin/activate
    		Use the virt env now, instead of the system python env.
    		See the shell prompt change to show '(env)' as the virt env name.
    		Must be done in each terminal shell where needed.
    	deactivate
    		Close the virt env & use the system python env now.
    	Consider virtualenvwrapper.
    		Maybe put all virt envs at ~/.virtualenv/?
    naming python program files: name.py; only one dot allowed by python interpreter.
    	A name w/ 2 dots cannot be easily imported (by python interpreter).
    	The py interp fails on 'import lab06.4', w/ SyntaxError; rename to lab06_4.py.
    'python' vs 'python -m' <file.py>; __name__ is '__main__' or not.
    	Make this test file, tname.py, w/ this content:
    		print __name__
    	python tname.py: Shows '__main__'
    	python -m tname.py: Shows 'tname'
    	Inside ipython, try 'import tname' then 'run tname'.
    		TBD, Don't know how to do this inside the simpler 'python' shell.
    		print tname.__name__
    Common mistake: TypeError: not enough arguments for format string
    	Soln: Wrap the args tuple for print cmd using format string w/ parentheses.
    	Error msg: TypeError: not enough arguments for format string
    	Syntax: print format % (arg1, arg2, arg3)
    	Example: print "string %s, int %d, float %f" % ('abc', 123, 42.42)
    		Output: string abc, int 123, float 42.420000
    	Suggest: Always use parens around the arg tuple.
    For vim and python: execute python program from inside vim: ":w !python"
    	vim probably needs to be built to include python; see ':version' o/p has +python.
    		Or +python3 if using that version.
    		Can both be included?
    	Open a python program inside vim or gvim.
    	Execute the program using this cmd: ":w !python"
    	See the resulting error or output on the screen.
    	TBD: Specify the configuration needed to do this.
    	Useful for debugging and making simple changes & running the code.
    Some useful web sites and pages.
    	http://stackoverflow.com/questions/tagged/python
    	http://stackoverflow.com/questions/530530/python-2-x-gotchas-and-landmines
    		Started in Feb, 2009.
    		Some behavior may have changed since then, but there are recent additions.
    	http://stackoverflow.com/questions/1011431/common-pitfalls-in-python
    		Marked as a duplicate, but is worth a read.
    Tools
    	Testing, Robot Framework
    	howdoi: Search stackoverflow.com answers from CLI.
    		Some details at the 'Find help ...' section above.
    	IDE: pycharm; download from https://www.jetbrains.com/pycharm/download/
    Techniques
    	README-driven-dev: http://tom.preston-werner.com/2010/08/23/readme-driven-development.html
    		Write the README file first as a spec, then write the code.

    
***
