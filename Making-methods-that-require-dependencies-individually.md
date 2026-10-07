Do you need to mark a method as requiring certain dependencies without installing them immediately?<br/>
Well, the solution is simple. Mark that method with your `@Grab`s and name it anything else than `install`.

Example:
```python
@Grab(repository = "octocat/loremipsum", commit = "1.0")
def messageBox(text: str):
  import loremIpsum

  loremIpsum.vbs(f"""
    MsgBox "{text}"
  """)
```

This will lazy-install the dependencies when the method is first ran.<br/>
It should not attempt to install them multiple times. (Although it may have threading issues!)

###### Note that the mentioned repository doesn't actually exist. It's an example.. obviously.
