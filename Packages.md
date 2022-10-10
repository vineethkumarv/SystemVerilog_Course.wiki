Packages are group of functions ,tasks ,classes that are shareable.Packages are meant for the code reusability similar to functions ,tasks and classes but all under one entity.  
                ![image](https://user-images.githubusercontent.com/113414009/194848639-c550a855-f45e-49ec-937e-83a4436d0e00.png)   

* In a package we can have classes,functions and tasks but cannot have modules.
* If two packages have similar functions,then we use package name followed by scope resolution operator to access that function.  
  
****Syntax :****  
  
    package <package_name>;
    ...    
    ...  
    endpackage :<package_name>; 
* To use a package in any module we should import the package using **_import_** keyword followed by **_package_name_**.
****Syntax :****    

`import <package_name>::<method_name>;`  
`import <package_name>::* ;//to import everything`    

****Example code****      

    package pack;
    int a;
    string k;
    class big;
    static int age;
    static string name;  
    function new(string s,int a);  
      this.name=s;this.age=a;   
    endfunction  
    endclass
    function assigning;
     a=big::age;
     k=big::name;
     $display("Package variables are accessed, name %0s,age %0d",k,a);
    endfunction
    function test;
     a=10;
     $display("In the package, variable a is %0d",a);
    endfunction
    endpackage     



