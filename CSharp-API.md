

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