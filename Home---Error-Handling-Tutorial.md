Welcome to the video-scripts wiki!

Mr. Tyler took the time to make the video and write the script from it using the Lua interactive interpreter so I though I would take the time to provide the program I wrote to see how the examples would react in a program. They do not react completely the same. This is my first time learning Lua, along with using some ESP8266 modules but I have been studying C, Python, and playing various micro-controllers for a while.

When working with this code, you will likely have to read through each section to figure out what to uncomment to make it work. It should be fairly straightforward although by the nature of this part his tutorial, the code does not lend itself to running with all the code at once, at least not the way I have written it.

I like to be able to read the explanation of the tutorial as I am writing the code. You will see lots of text take from the tutorial. It takes a little more time to do it this way but if you refer to it later, it saves time.

Here is the code:


    -- program: p11_errorHandling.lua
    -- This program shows some applications of error handling.

    --[[
    The tutorial author talks about errors here:
    Lua has two categories of errors that can be communicated across function calls.

    The first category includes exception-like errors. The second includes errors given by return values.

    Now, the documentation avoids words like "exception," "throw," and "catch." But I'm going to use the exception language because I think it 
    clearly communicates the behavior that's going on here.

    First I'll show you an example of an error thrown by the standard library which is then caught by the interpreter and printed.
    --]]
    --[[
    Sections of code relevant to specific sections are surrounded by rows of asterisks.
    The relevant sections of code need to be uncommented to run the program for that section. They are also marked by commented asterisks.
    --]]
    -- **********************************************************************************************
    -- io.write(false)	-- **********************************************************************
    -- ***************************************************************
    --[[
    When the code above is executed, here is the error:
    lua: pp11_errorHandling.lua:4: bad argument #1 to 'write' (string expected, got boolean)
    stack traceback:
	    [C]: in function 'write'
	    pp11_errorHandling.lua:4: in main chunk
	    [C]: in ?
--]]

--[[
In this case, there's a bad argument to the io.write function.
-- ***********************************************************************************************
If you want to throw a custom exception error, then you can call the built-in error function with a string describing the error.
--]]
-- **********************************************************************
-- function f()		-- *********************************************************
--   error('my error msg') -- ***************************************************
-- end			-- ***********************************************
--f()		-- ******************************************************
-- *********************************************************************
--[[
Here is the error message produced by the above code, function f(), note the custom error message printed:
lua: pp11_errorHandling.lua:32: my error msg
stack traceback:
	[C]: in function 'error'
	pp11_errorHandling.lua:32: in function 'f'
	pp11_errorHandling.lua:34: in main chunk
	[C]: in ?
    --]]
    -- **********************************************************************************************************

    --[[
    The built-in assert function accepts as input a boolean and an error message. It throws the error message if the boolean is false,
    like this:
    --]]
    -- ***************************************************************************************************
    -- cond = false			-- ******************************************
    -- assert(cond, 'ruh-roh')	-- *****************************************
    -- ***********************************************************************************
    --[[
    Error message produced:
    lua: pp11_errorHandling.lua:50: ruh-roh
    stack traceback:
	    [C]: in function 'assert'
	    pp11_errorHandling.lua:50: in main chunk
	    [C]: in ?
    --]]
    -- However, if the condition is true, then it simply returns the inputs it receives.
    -- *********************************************************************************
    -- cond = true		-- ****************************
    -- function g()		-- ***************************
    --   return assert(cond, 'ruh-roh') -- ***************
    -- end			-- ************************
    -- print(g())		-- **************************
    -- ********************************************************************************8

    --[[
    A common pattern in Lua, for functions that return error messages, is to first return a boolean indicating success or failure, followed by,
    in the success case, the useful return values; or in the failure case, an error message.

    assert works well with this pattern. I'll demonstrate by creating two functions that return success or failure depending on which one I
    call.
    --]]
    -- **************************************************************************
    function bad()
      return false, 'was bad'
    end

    function good()
      return true, 42
    end

    -- assert(bad())	-- *****************************************************
    --[[
    The assert(bad()) call produces the following error:
    lua: pp11_errorHandling.lua:94: was bad
    stack traceback:
	    [C]: in function 'assert'
	    pp11_errorHandling.lua:94: in main chunk
	    [C]: in ?
    --]]
    print(assert(good()))

    --[[
    The built-in pcall function makes protected function calls. It basically wraps a call to catch exceptions.

    You use it by first sending in the function that you want to call followed by parameters that you want to give to it.
    --]]
    pcall(print, 'a good call')

    --[[
    It calls the function with the given parameters. The first return value is going to be a boolean indicating success or failure. The 
    others are either going to be the called function's return values, or an error message if an exception was thrown.

    I'll give an example of a case where an exception is thrown.
    --]]
    --[[
    Here is an example where it is good to find out what happens when certain coomands are used in a program versus used in the
    interactive interpreter.:
    --]]
    print('The following prints like the result was coming from the interactive interpreter:')
    print(pcall(io.write, false))
    print()
    print('The following code just prints the boolean result. I will not pretend to know why.')
    result = pcall(io.write, false)
    print(result)
    --[[
    In summary, pcall converts exception-like errors into return-value errors. I like to think of it as a sort of inverse of the assert
    function. SEE tutorial for diagram in this section.
    --]]
    --[[
    There's another built-in function called xpcall which offers basically the same functionality as pcall, except that one of its input 
    parameters is a callback function to handle exception-like errors.
    --]]