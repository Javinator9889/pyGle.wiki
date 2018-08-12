Every time we want to **initialize pyGle**, we have to always do the following:

```python
from pyGle import PyGle  # Importing the class
```
Now, we have some ways to initialize the class object:

1. **Enabling history**: each search we will do in a future will be *saved and stored* in a private data-structure, so you will be able to recover it and work with the results.
```python
pSearch = PyGle(enable_history=True)
```

2. **Using session cookies**: as a faster way to navigate through Google, you can enable *cookies* so some pages will not need to be loaded.
```python
pSearch = PyGle(use_session_cookies=True)
```

3. **Defining a query** for searching: with this option enabled, you can directly *do a search* without defining anything else.
```python
# Just defining the query
pSearch = PyGle(query="your_query")

# Doing directly a search
search_results = PyGle(query="your_query").doSearch()  # This will return a Future object
```
Of course, you can combine the *three options* mentioned above

4. **Defining nothing**: using the default constructor, so there will be **no history** and **no session cookies**.
```python
pSearch = PyGle()
```

***

A point that is always necessary is **to define** a query. The query are that words you would like to search at Google. So once you have `PyGle` object initialized, you can define (or *redefine*) the query with:
```python
pSearch.withQuery("your_query")
```

As mentioned at [README.md](https://github.com/Javinator9889/pyGle/blob/master/README.md), **all methods start** with `with`, and when constructing and defining options, you can *recursively* define everything at the same time. For example, you can do:
```python
# Directly at constructor
def demostrateFunctionA(history_enabled: bool = False, cookies_enabled: bool = False):
    pSearch = PyGle(enable_history=history_enabled, use_session_cookies=cookies_enabled).withQuery("query").withTextInTitle("text_in_title").withContainingTwoTerms("term 1", "term 2")
    # Do stuff

# Once PyGle object is initialized
def demostrateFunctionB(history_enabled: bool = False, cookies_enabled: bool = False):
    pSearch = PyGle(enable_history=history_enabled, use_session_cookies=cookies_enabled)
    pSearch.withQuery("query").withTextInTitle("text_in_title").withContainingTwoTerms("term 1", "term 2")
    # Do stuff
```

Finally, each time we want to **perform a search**, we must call the method `doSearch()`, which will identify *which Google page* are we using (Google Images, Google News, Google Search, etc.) and get the results automatically.

This method also includes an option for *torifying* the search. As we can read [at this section of README.md](https://github.com/Javinator9889/pyGle#torify), *torifying* will allow us to navigate through a proxy so no one can see what we have searched.

For doing and finishing with the search, we have to do:
```python
search_results = pSearch.doSearch()

# Using Tor
search_results = pSearch.doSearch(torify=True)
```

***

For **handling** results, we must know that the object that `doSearch()` returns is a **[Future](https://docs.python.org/3/library/concurrent.futures.html#concurrent.futures.Future)**, which means that will have the search results when available.

For obtaining the object containing the results, we do:
```python
results = search_results.result()

# We can define a timeout so if some time passed, the search job is cancelled
results = search_results.result(timeout=10)
```

The obtained object is a [List](https://docs.python.org/3/tutorial/datastructures.html#more-on-lists) which contains a [dictionary](https://docs.python.org/3/tutorial/datastructures.html#dictionaries).

So the *length* of the list are the **number of results**, in which the latest position are statistics.


***

At the following pages you will see **how is data structured** inside the list, so you can navigate through it

[<<< Previous page](https://github.com/Javinator9889/pyGle/wiki/Installation) - [Next page >>>]()