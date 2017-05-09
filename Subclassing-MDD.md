To subclass nDDict you can use this minimal template:

```matlab
classdef mySubclass < nDDict
  % mySubclass class inherets from the nDDict class
  
  properties (Access = private)
    data_pr        % Storing the actual data (multi-dimensional matrix or cell array)
    axis_pr        % 1xNdims - array of nDDictAxis classes for each axis. Ndims = ndims(data)
    axisClass = nDDictAxis
  end
  
  methods (Static)
      % ** start Import Methods **
      %   Note: these can be called as static (ie class) methods using
      %   uppercase version or as object methods using lowercase version
      function obj = ImportDataTable(varargin)    % Function for importing data in a 2D table format
        % instantiate object
        obj = mySubclass();
        
        % call object method
        obj = importDataTable(obj, varargin{:});
      end
      
      function obj = ImportData(varargin)
        % instantiate object
        obj = mySubclass();
        
        % call object method
        obj = importData(obj, varargin{:});
      end
      
      function obj = ImportFile(varargin) % import linear data from data file (using importDataTable method)
        % instantiate object
        obj = mySubclass();
        
        % call object method
        obj = importFile(obj, varargin{:});
      end
      % ** end Import Methods **
    end

end
```

***

To subclass nDDictAxis, you must also subclass nDDict with this minimal template:

```matlab
classdef mySubclass < nDDict
  % mySubclass class inherets from the nDDict class
  
  properties (Access = private)
    data_pr        % Storing the actual data (multi-dimensional matrix or cell array)
    axis_pr        % 1xNdims - array of myAxisSubclass classes for each axis. Ndims = ndims(data)
    axisClass = axisSubclass
  end
  
  methods (Static)
    % Same as above
  end

end
```

```matlab
classdef myAxisSubclass < nDDictAxis
end
```