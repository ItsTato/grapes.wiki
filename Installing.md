# Through PYPI
**WARNING:** This method is currently not functional

To obtain `grapes` through pypi run the following command in your terminal (if you're using virtual environments, make sure you have yours enabled!)

```sh
pip install grapesdb
```

After that, test it out by importing it
```py
import grapes
```

# Through downloading
**WARNING:** This will only work in the project it is dropped into (you will have to copy+paste it in every project which uses it.
**WARNING:** Use [this method](https://github.com/ItsTato/grapes/wiki/Installing#through-site_packages-insertion) to prevent that.
Download the `grapes` folder (found at /`src`/ of this GitHub repository) and insert it into your project of choice!

After that, test it out by importing it
```py
import grapes
```

# Through `site_packages` insertion
Download the `grapes` folder (found at /`src`/ of this GitHub repository) and insert it into your `site_packages` folder.

If you don't know where it is just run the following snippet of Python!
```py
import site
site.getsitepackages()
```

After that, test it out by importing it
```py
import grapes
```