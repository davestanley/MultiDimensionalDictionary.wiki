To subclass MDDRef and it's [MDD](https://github.com/davestanley/MultiDimensionalDictionary/wiki/Subclassing-MDD) property you can use this minimal template:

```matlab
classdef mySubclass < MDDRef & matlab.mixin.Copyable
  % mySubclass class inherets from the MDDRef class
  
  properties (Access = private)
    valueObj
    valueObjClass = MDDsubclass
  end
  
  methods
    
    function obj = mySubclass(varargin)
      metaObj = ? mySubclass;
      valueObjClass = metaObj.PropertyList(strcmp('valueObjClass', {metaObj.PropertyList.Name})).DefaultValue;
      
      obj@MDDRef(valueObjClass, varargin{:});
    end
    
  end
end
```