
Only a [basic wrapper](https://github.com/blong42/clearsilver/tree/master/csharp) has been created for C#. 

```csharp

namespace Clearsilver {

  class Hdf {
     Hdf();                                       // creates a new HDF dataset
     void setValue(string name, string value);    
     string getValue(string name);
  }

  class CSTContext {
     CSTContext(Hdf hdf);
     void parseFile(string filename);
     string render();
  }

}
```