Some things which are known not to be implemented or work properly:
 
 - label and goto
 
 - tail-call optimisation in return
 
 - only limited standard libraries
 
 - proper handling of __metatable
 
 - ...
 

Functions defined in a loop, _while_, _repeat_ and _for_, **and** when
the loop is exited with a _break_ from inside an _if_ will generate an
error when called. For example the functions defined in

    for i=1,10 do
      a[i] = {set = function(x) i=x end, get = function () return i end}
      if i == 3 then break end
    end

**Note:** This only occurs if the loop is actually exited with the
break, otherwise there is no problem.