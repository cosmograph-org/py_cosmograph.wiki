# 2022-12-29



# 2022-12-28

## Should we make a Python library strictly replicates Cosmos functionality, or should we add additional logic to improve the user experience?

I'd say both. 

I propose having some base python functions that add the thinest layer possible to Javascript. Something that a person that knows the JS layer can recognize and use. 
Then we add layers to this to bring the interface to something that is as python-idiomatic as possible.

One of your options is doing python to "add additional logic to improve the UX". 
I'd say we want to make the UX of JS as good as possible too. 
Since the actual "engine" is in JS, we let JS do what it needs to do to offer broad functionalities with great UX (for JS developers), and just add layers on it to offer the same functionalities, but adapted to python users of various profiles (the main one for me being the data analyst (including the data scientist).

Below is some code to **illustrate** (just illustrate) how that could work.

```python
def _cosmos_graph(canvas, config):
    """Python binder to cosmos.Graph"""
    
def _cosmos(graph_data, *, canvas=None, config=None):
    """Base function to make an IPythong.display.Javascript object containing a graph viz"""
    display_cosmos()
    set_data(graph_data)
    fit_view()
    # Right now, none of these functions return anything, 
    # but we might want to change that so they return the object that's being displayed
    
def cosmos(links, nodes=None, *, background_color='black', node_size='auto',...):
    """Main python interface to making a graph.
    Takes care of offering a python user-friendly interface to the base _cosmos function.
    """
```

## How do we keep JS and python in sync?

The python functionality depends on the JS interface. 
If the latter changes, the former will break.

So how do we enable JS to evolve while maintaining the python layer?

If the JS interface doesn't evolve too fast, we can just review the python when the JS changes. 
But if we want to let JS evolve fast, and freely, something else needs to be done. 

One option is to have python parse the JS and extract the information it needs to automatically create its interface. 

Another option is to have both JS and Python source their interfaces from a common place -- say, some interface specifying JSON or INI file.

Whatever it is, tests and CI will be important here. And that opens a whole other question.

## How should we test the python wrapper?

Of course, smoke tests are good to have. But we should go a bit further. 

For example, we should have tests produce the HTML or Javascript objects and then test some condition they must have. 

We could also consider having these objects create an image which can then be validated using some basic image processing tools.

