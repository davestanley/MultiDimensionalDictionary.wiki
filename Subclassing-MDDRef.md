To subclass MDDRef and it's [MDD](https://github.com/davestanley/MultiDimensionalDictionary/wiki/Subclassing-MDD) property you can use this minimal template:

```matlab
classdef mySubclass < MDDRef & matlab.mixin.Copyable
  % mySubclass class inherets from the MDDRef class
  
  properties (Access = private)
    baseObj
    baseObjClass = MDDsubclass
  end
  
  methods
    
    function obj = mySubclass(varargin)
      metaObj = ? mySubclass;
      baseObjClass = metaObj.PropertyList(strcmp('baseObjClass', {metaObj.PropertyList.Name})).DefaultValue;
      
      obj@MDDRef(baseObjClass, varargin{:});
    end
    
  end
end
```