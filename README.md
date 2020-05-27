DT42 trainer library and application


**Build Wheel Package**

***

Execute the command in project root dir:  
`$ python3 setup.py bdist_wheel`  
The wheel package will be created in dist/.  

**Build Debian Package**

***

Execute the command in project root dir:  
`$ git checkout debian`  
`$ debuild -us -uc`  
The Debian package will be created in ../.  