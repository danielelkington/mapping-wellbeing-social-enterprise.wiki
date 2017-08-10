`/*`
    `Here explain in detail what the function will do.` 
`*/`

`// Notice the capital letter for at the start of the method name. `
`public static int MinFunction(int n1, int n2) {`
   `// You can have these type of comments but keep them to a minimum and only at complex parts of code. `
   
   `// All private member variables will have a '_' in their identifier.  ` 
   `int _minVaule;`
   
   `// All others variables will be thisSortOfCase. `   
   `int total = n1 + n2;    `
   
   `if (n1 > n2)`       
      `_minVaule = n2;`   
   `else`     
    ` _minVaule = n1;`  
  ` return _minVaule; `
`}`