
#### View these markdown files outside the Github web site

there are several tools.
`Grip` seems to work nicely.
Install with `pip`.

```BASH
> pip install --user grip
```

And then call it on the markdown file. 

```BASH
> grip Production-Notes.md
 * Running on http://localhost:6419/ (Press CTRL+C to quit)
```

`Grip` adds a title element which isn't pretty.
Add the `--title=""` option to make it go away.

```BASH
> grip --title="" Production-Notes.md
 * Running on http://localhost:6419/ (Press CTRL+C to quit)
```

`Grip` starts a web server on a special port.
Simply open that port in a web browser to view the document.
Or add the `--browser` or `-b` option to open automatically 
in a new tab of your default browser.

```BASH
> grip --title="" --browser Production-Notes.md
 * Running on http://localhost:6419/ (Press CTRL+C to quit)
```

It will be in html, so can be printed or saved in 
whatever the desired format is.

