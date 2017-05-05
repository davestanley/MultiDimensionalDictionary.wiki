To subclass nDDict you can use this minimal template:

'''matlab
classdef mySubclass < nDDict
  % mySubclass class inherets from the nDDict class
  
  properties (Access = private)
    data_pr        % Storing the actual data (multi-dimensional matrix or cell array)
    axis_pr        % 1xNdims - array of gvArrayAxis classes for each axis. Ndims = ndims(data)
    axisClass = nDDictAxis
  end

end
'''

***

To subclass nDDictAxis, you must also subclass nDDict with this minimal template:

'''matlab
classdef mySubclass < nDDict
  % mySubclass class inherets from the nDDict class
  
  properties (Access = private)
    data_pr        % Storing the actual data (multi-dimensional matrix or cell array)
    axis_pr        % 1xNdims - array of gvArrayAxis classes for each axis. Ndims = ndims(data)
    axisClass = axisSubclass
  end

end
'''

'''matlab
classdef myAxisSubclass < nDDictAxis
end
'''