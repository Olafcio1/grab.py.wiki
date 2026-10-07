First of course you need to install grab.py itself (refer to the previous wiki page).<br/>
Then, you can start using it by adding for example this onto your script:

```python
@Grab(repository = "Olafcio1/powershell.py", commit = "1.0")
def install():
  ...
```

So what happened here?

1. The `@Grab` annotation: this is globally defined as grab.py auto-imports itself when you install it correctly.<br/>It downloads the dependency you asked for from GitHub.

2. The `install` method name: this indicates the dependencies will be installed immediately, and the method body will not be changed.

3. The `...`: this indicates the method body should be treated as synthetic.<br/>It's a Python feature. (it's equivalent to `pass`)

<hr/>

But! It is also recommended that in all your python projects you make, whether they use grab.py or not, declare a `__grab__.py` file. It can look like the following:

```python
__module__ = {
  "name": "lorem_ipsum"
}
```

This is for multiple reasons:
- if your repository name contains non-operator characters, it would break imports;
- this file may be used for more information by grab.py in the future.

<hr/>

###### [Here's that project I specified that also uses grab.py.](https://github.com/Olafcio1/powershell.py) Although it does have any dependencies itself.
