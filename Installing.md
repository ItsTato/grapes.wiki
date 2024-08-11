# Through PyPi

To obtain `grapes` through PyPi run the following command in your terminal (if you're using a virtual environment, make sure you have it enabled!)

```sh
pip install grapesdb
```

After that, test it out by importing it
```py
import grapes
```

# Through Downloading
**WARNING:** This will only work in the project it is dropped into (you will have to copy and paste it into every project which uses it.
**WARNING:** If you still wish to have it localized instead of using PyPi, use [this method](https://github.com/ItsTato/grapes/wiki/Installing#through-site_packages-insertion) to prevent that.
Download the `grapes` folder (found at /`src`/ of this GitHub repository) and insert it into your project of choice!

After that, test it out by importing it
```py
import grapes
```

# Through `site_packages` Insertion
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