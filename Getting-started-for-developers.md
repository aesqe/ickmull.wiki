You don't need to worry about setting up the development tools if you just want to use the ickmull stylesheet to transform XHTML into ICML for importing into [InDesign](/p/ickmull/wiki/InDesign). However, if you'd like to improve the quality of the transformation or add more support to ickmull, please follow the steps below to get started. 

# <a name="Repository_Setup"></a>Repository Setup[](#Repository_Setup)

In your terminal: 
<pre class="prettyprint"># Get a space to work on the project
$ mkdir ickmull.googlecode.com
$ cd ickmull.googlecode.com

# Checkout the source
$ hg clone https://ickmull.googlecode.com/hg/ default
requesting all changes
adding changesets
adding manifests
adding file changes
added 30 changesets with 147 changes to 56 files
updating working directory
52 files updated, 0 files merged, 0 files removed, 0 files unresolved
$ cd default/

$ ls
ickmull &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; ickmull.egg-info &nbsp; &nbsp; &nbsp; &nbsp;setup.cfg &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; setup.py

# Make a virtual environment for these packages
$ virtualenv env-ickmull
New python executable in env-ickmull/bin/python
Installing setuptools............done.

# Turn on the virtual environemnt
$ source env-ickmull/bin/activate

# Get all of the dependencies installed
(env-ickmull)$ python setup.py develop</pre>

# <a name="Running_the_tests"></a>Running the tests[](#Running_the_tests)

You'll need to have installed [nose](http://somethingaboutorange.com/mrl/projects/nose/0.11.3/) already.  
<pre class="prettyprint"># Go to your checkout and turn on the virtual environemnt
$ source env-ickmull/bin/activate

# Get all of the dependencies installed
(env-ickmull)$ nosetests
An improperly-formed ICML document should not be able to be successfully validated. ... ok
An ICML document should be able to be successfully validated. ... ok
An XHTML document should be able to be transformed into an ICML document. ... ok
All XHTML documents collected for smoketesting should be able to be transformed into an ICML document that matches the saved version. ... ok
An XHTML document should be able to be transformed into an ICML document that passes validation. ... ok
All XHTML documents collected for smoketesting should be able to be transformed into an ICML document that passes validation. ... ok
An XHTML document with many-paragraph footnotes should not be able to be transformed into an ICML document without warning the user. ... ok

Name &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;Stmts &nbsp; Exec &nbsp;Cover &nbsp; Missing
-------------------------------------------------
ickmull &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; 1 &nbsp; &nbsp; &nbsp;1 &nbsp; 100% &nbsp; 
ickmull.externals &nbsp; &nbsp; &nbsp; 1 &nbsp; &nbsp; &nbsp;1 &nbsp; 100% &nbsp; 
ickmull.icml &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; 14 &nbsp; &nbsp; 14 &nbsp; 100% &nbsp; 
ickmull.xhtml &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;13 &nbsp; &nbsp; 13 &nbsp; 100% &nbsp; 
-------------------------------------------------
TOTAL &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;29 &nbsp; &nbsp; 29 &nbsp; 100% &nbsp; 
----------------------------------------------------------------------
Ran 7 tests in 5.127s

OK</pre>

# <a name="Smoketesting"></a>Smoketesting[](#Smoketesting)

The test suite for ickmull uses nose and Python to help <tt>smoketest</tt> the stylesheet. Here's how it works: 

1.  Python collects every single <tt>.html</tt> file in <tt>ickmull/tests/files/smoketests/</tt>2.  It transforms the XHTML in the file into ICML using the stylesheet in <tt>ickmull/externals/xslt/tkbr2icml.xsl</tt>3.  It comparse the <tt>.icml</tt> file in <tt>ickmull/tests/files/smoketests/</tt> (the _expected_ result) with the same name as the <tt>.html</tt> file to make sure the generated ICML is **exactly** the same4.  It validates each ICML output against the base ICML schema5.  It reports any differences

If it finds any differences between what was generated and what was expected (in the standalone <tt>.icml</tt>) file, it outputs a diff. Here's an example of a change in the XSLT that called the character style for <tt>&lt;em&gt;</tt> in [InDesign](/p/ickmull/wiki/InDesign) <tt>emphasis</tt> instead of <tt>i</tt>: 
<pre class="prettyprint">======================================================================
FAIL: All XHTML documents collected for smoketesting should be able to be transformed into an ICML document that matches the saved version.
----------------------------------------------------------------------
Traceback (most recent call last):
&nbsp; File "/Users/abdelazer/repos/ickmull.googlecode.com/default/env-ickmull/lib/python2.6/site-packages/nose-0.11.3-py2.6.egg/nose/case.py", line 186, in runTest
&nbsp; &nbsp; self.test(*self.arg)
&nbsp; File "/Users/abdelazer/repos/ickmull.googlecode.com/default/ickmull/tests/test_xhtml.py", line 76, in test_xhtml_icml_output_same_smoke
&nbsp; &nbsp; raise AssertionError('XML documents for %s did not match. Diff:\n%s' % (xhtml_docname, diff))
AssertionError: XML documents for DraftForJEP did not match. Diff:
--- &nbsp;

+++ &nbsp;

@@ -111,7 +111,7 @@

&nbsp; &nbsp; &nbsp; &nbsp;&lt;CharacterStyleRange AppliedCharacterStyle="CharacterStyle/[No character style]"&gt;
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp;&lt;Content&gt;This article is &lt;/Content&gt;
&nbsp; &nbsp; &nbsp; &nbsp;&lt;/CharacterStyleRange&gt;
- &nbsp; &nbsp; &nbsp;&lt;CharacterStyleRange AppliedCharacterStyle="CharacterStyle/i"&gt;
+ &nbsp; &nbsp; &nbsp;&lt;CharacterStyleRange AppliedCharacterStyle="CharacterStyle/emphasis"&gt;
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp;&lt;Content&gt;not&lt;/Content&gt;
&nbsp; &nbsp; &nbsp; &nbsp;&lt;/CharacterStyleRange&gt;
&nbsp; &nbsp; &nbsp; &nbsp;&lt;CharacterStyleRange AppliedCharacterStyle="CharacterStyle/[No character style]"&gt;
@@ -125,7 +125,7 @@

&nbsp; &nbsp; &nbsp; &nbsp;&lt;CharacterStyleRange AppliedCharacterStyle="CharacterStyle/[No character style]"&gt;
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp;&lt;Content&gt; is that XML editorial and production workflows &lt;/Content&gt;
&nbsp; &nbsp; &nbsp; &nbsp;&lt;/CharacterStyleRange&gt;
- &nbsp; &nbsp; &nbsp;&lt;CharacterStyleRange AppliedCharacterStyle="CharacterStyle/i"&gt;
+ &nbsp; &nbsp; &nbsp;&lt;CharacterStyleRange AppliedCharacterStyle="CharacterStyle/emphasis"&gt;
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp;&lt;Content&gt;do&lt;/Content&gt;
&nbsp; &nbsp; &nbsp; &nbsp;&lt;/CharacterStyleRange&gt;
&nbsp; &nbsp; &nbsp; &nbsp;&lt;CharacterStyleRange AppliedCharacterStyle="CharacterStyle/[No character style]"&gt;
@@ -143,7 +143,7 @@
...</pre>