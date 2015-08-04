Doing Calculations with Leaves
==============================

Supposedly, you can do some calculations on the leafs!  This would be
spectacular for my view an array as an image tool.  However, it turns
out that the documentation is poor and the behavior is not obvious (at
least to me).  This document is a collection of my notes while I try to
understand what it going on.  At some point, it may get revised and
offered as additional documentation.

Initial Impressions
-------------------

Launching the tool is the easiest part.  It's under “Datasets →
Calculate…”  This brings up the following window:

![The calculate window](images/calculate_window.png)

Mousing over the regions reveals the following tool tips:

+   Saved expressions: “Saved expressions.”

+   Statements: “Set of python statements that
    will be executed before the expression is evaluated. This can be
    used to import additional modules or do preliminary calculations to
    simplify the expression.”

+   Expression: “The results of the expression will be  saved in
    the result table. This field must contain a valid expression that
    returns a pytables array, list or scalar.

    The expression can contain references to open data nodes. A
    reference can either be absolute and start from a file name or
    relative to the current group.  Data refenrence is a string which is
    build by joining group names that lead to the data by dots. For
    example: "filename.h5.some_group.sub_group.mydata". If "sub_group"
    is the current group then the string "mydata" can  be used as
    reference.”

+   Save: “Store expression for future use.”

+   Remove: “Remove the selected expression from the saved expressions
    list.”

+   Result table: “Reference to the destination for the expression
    result. Data refenrence is a string which is build by joining group
    names that lead to the data by dots. For example:
    "filename.h5.some_group.sub_group.myresult". If "sub_group" is the
    current group then the string "myresult" can  be used as reference.

    The result table must not exitst.”

+   Apply: Nothing

+   Close: Nothing

Of these, “Save expressions,” “Save,” “Remove,” “Result table,” “Apply,”
and “Close” appear very straight forward.  You can save and remove
expressions, apply the expressions and put the result somewhere, and
close the window.  It's the remaining three that are causing me to
scratch my head due to what appears to be inconsistent behavior.

Statements
----------

This one appears to be straight forward.  You put in your instructions
and some of the back end things can be done.  We could `import numpy`
for later use.  In fact, the simple answer is: this does work.

These are passed to `exec` to populate the local and global dictionaries
just before the expression below is passed to `eval`.  The global
dictionary passed to `eval` is updated with the environment results of
the `exec` call.

Expression
----------

This one is a head scratcher.  I attempted multiple combinations.  As
far as I can tell, this is allowed to be a *single* logical line.  If
you have more than two lines such as

    1
    2

you will get the oh so helpful error of `invalid syntax (<string>, line
2)`.  If you pass in

    [1,
    2]
    3

you instead get the error `unexpected EOF while parsing (<string>, line
3)`.  If you have `1` on a line, you get a successful return and the
value of 1 is placed in the appropriate array.  Of course, if you pass
in a list you get the error `objects of type ``list`` are not supported
in this context, sorry; supported objects are: NumPy array, record or
scalar`, so there are a few things that need to be reviewed.

It's all well and good, but how do we reference a particular dataset?
If you follow the instructions and try say `example.h5.RGB`, you get an
error `name 'example' is not defined`.  If you try to pass use it as a
string `'example.h5.RGB'`, you get `Array objects cannot currently deal
with void, unicode or object arrays` and the result table is added to
'/'.  You can't see it and you can't delete the new table.  What fun!
To reuse the table name, you must close ViTables and reopen the file.

Attempting to print the global variables passed to the
`vitables.calculator.evaluator.evaluate` reveals an empty dictionary.

Well, I found it.  They missed a '$' in describing the array.  So, if
you had a file `example.h5` that had an array `RGB` you would reference
via `$example.h5.RGB`.

If you try to return a string or None, you get the error `Array objects
cannot currently deal with void, unicode or object arrays`.  That's
fine, we can just put in some additional type checking.  A byte array
(`b"array"`) is perfectly legitimate and puts the value in as a scalar
(it appears).  Actually, it makes less sense to rework the error codes.
It's clear enough when the error happens, but should be mentioned in the
documentation.  However, the one real problem is the group is created
and cannot be removed without restarting ViTables.  Now for the
details!  Futzing around with it, the deal is the conversion of a
`numpy.array` that has type Void (None), Unicode (str), or Object.
PyTables cannot handle these.  After getting the result from
`vitables.vttables.calculator.evaluator.evaluate`, *if the result is not
a NumPy array or a list, it is converted to a NumPy array of size
`(1,)`*.

Oh, you can't pass in a file object using the `$example.h5` syntax.  It
*must* be a leaf node containing data such as an array.  If you pass in
the file reference, it will just complain about not being able to find
the group even though a file object is a group (I think).

Running Thoughts
----------------

+   One way to improve the response would be to parse the statements and
    expression for valid syntax.  This would provide the user more
    direct feed back.  This would also allow to check for a single
    logical line in the expression.
+   Additionally, I'm not completely sure why the statements and
    expression are sepparate.  It may be due to the need to have a final
    unique item after the expression is evaluated.  How would you
    distinguish a local variable from the true result?
+   We could make the calculation window a top level item and let the
    user keep is open and do more manipulations.  This would prevent
    having to constantly open the window after every use.
+   The reason lists are not recognized in the calculate window is
    because they are explicitly removed in `vitables.vttables.buffer.py`
    on line 49.  This means the documentation needs to be updated and
    line 355 in vitables/calculator/calculator.py `needs to be corrected
    to convert potential lists into NumPy arrays.

Real Documenting
----------------

The data in the leaf nodes can be manipulated via Python commands by
using the calculate utility.  To launch it, simply go to “Datasets →
Calculate…”  You will then be presented with the following window

![The calculate window](images/calculate_window.png)

The statements panel is where you place the bulk of your instructions.
This is used to establish the globals in the environment where the
expression will be evaluated.  To simplify the possible expressions,
`from numpy import *` is executed for you.  The expression must be a
single logical line of Python code that returns a PyTables array, a
NumPy array, a list (something screwy is going on here), or a scalar.
This result is then placed in a table named using the “Results table”
entry in the group currently selected in the database tree.  To generate
a temporary table, simply use the Query results group.  

You can reference a dataset in the expression using the path to the
dataset.  If the dataset 'mydata' is in the currently selected group,
you can use '$mydata' to reference it.  Otherwise, you must give the
path to the dataset '$filename.h5.group.mydata'.  This replacement is only
done in the expression.  In this way, you should pass the dataset to
functions.  You can use array slicing to pass in a single item (i.e
`$example.h5.group.mydata[0,:]` works).

You are supposed to be able to save a calculation, but it is not working
properly at the moment.

