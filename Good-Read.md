1) React.js Introduction For People Who Know Just Enough jQuery To Get By

   http://reactfordesigners.com/labs/reactjs-introduction-for-people-who-know-just-enough-jquery-to-get-by/



2) Css Unit: em , pt, px, %

from http://kyleschaeffer.com/development/css-font-size-em-vs-px-vs-pt-vs

         Generally, 1em = 12pt = 16px = 100%


3) Very Very Interesting Topic , ImageProcessing for .NetCore

https://github.com/dotnet/corefx/issues/2020


4) .NET Pcl on WinXP

 http://nicolaiarocci.com/taming-portable-class-libraries-and-net-framework-4/


5) Microsoft's CoreRT turns C# into cross-platform C++

http://www.infoworld.com/article/3131551/open-source-tools/microsofts-corert-turns-c-into-cross-platform-c.html

6) WriteableBitmap

https://msdn.microsoft.com/en-us/library/system.windows.media.imaging.writeablebitmap.aspx

7) DrawLineAA

https://courses.engr.illinois.edu/ece390/archive/archive-f2000/mp/mp4/anti.html#algo




    bool is64BitsApp = System.Runtime.InteropServices.Marshal.SizeOf(typeof(IntPtr)) == 8; //this check if app is 32 or 64 bits
            //Type glfwInterop = (IntPtr.Size == 8) ? typeof(Glfw64) : typeof(Glfw32); //this check actual machine 32 or 64 bits, not app is 32 or 64 bits
            Type glfwInterop = (is64BitsApp) ? typeof(Glfw64) : typeof(Glfw32);