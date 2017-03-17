It is important to ensure that you build Boost.Python using the same version of python you will be using for wrapping. Otherwise irritating link errors can happen.

On Windows:

 1. Install boost sources under, say, C:/Boost/<boost_version>
 1. Open Visual Studio 2015 developer console, and `cd` to that boost source folder
 1. Make sure that the version of python you wish to use is the active one:
    ```
    python -i
    Python 3.6.0 (v3.6.0:41df79263a11, Dec 23 2016, 07:18:10) [MSC v.1900 32 bit (Intel)] on win32
    Type "help", "copyright", "credits" or "license" for more information.
    >>> quit()
    ```
 1.  `.\bootstrap --with-libraries=python`
 1. Edit user-config.jam, adding lines like 
    ```
    using python
        : 3.6                                                                           # Version
        : C:\\Users\\brunsc\\AppData\\Local\\Programs\\Python\\Python36-32\\python.exe  # Python Path
        : C:\\Users\\brunsc\\AppData\\Local\\Programs\\Python\\Python36-32\\include     # include Path
        : C:\\Users\\brunsc\\AppData\\Local\\Programs\\Python\\Python36-32\\libs        # lib path(s)
        ;
    ```
 1. `.\b2 --user-config=user-config.jam --with-python link=shared --clean`
 1. `.\b2 --user-config=user-config.jam --with-python link=shared install`
 1. Use dependency walker to verify that the resulting library (say boost_python3-vc140-mt-1_63.dll) links to the correct version of python.