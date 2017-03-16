It is important to ensure that you build Boost.Python using the same version of python you will be using for wrapping. Otherwise irritating link errors can happen.

On Windows:

 1. Install boost sources under, say, C:/Boost/<boost_version>
 1. Open Visual Studio 2015 developer console, and `cd` to that boost source folder
 1.  `.\bootstrap --with-libraries=python`
 1. Edit project-config.jam, adding a line like 
    - `using python : 3.6 : C:/Users/brunsc/AppData/Local/Programs/Python/Python36-32/python ;`
 2.  `.\b2 install link=shared`