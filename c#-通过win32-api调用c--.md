 ````````using System;
using System.Collections.Generic;
using System.Linq;
using System.Runtime.InteropServices;
using System.Text;
using System.Threading.Tasks;

namespace DynamicLoadDll {
    public class NativeMethod {
        [DllImport("kernel32.dll", EntryPoint = "LoadLibrary")]
        public static extern int LoadLibrary(
            [MarshalAs(UnmanagedType.LPStr)] string lpLibFileName);

        [DllImport("kernel32.dll", EntryPoint = "GetProcAddress")]
        public static extern IntPtr GetProcAddress(int hModule,
            [MarshalAs(UnmanagedType.LPStr)] string lpProcName);

        [DllImport("kernel32.dll", EntryPoint = "FreeLibrary")]
        public static extern bool FreeLibrary(int hModule);
    }
}
****************************************************************************************
using System;
using System.Collections.Generic;
using System.Linq;
using System.Runtime.InteropServices;
using System.Text;
using System.Threading.Tasks;

namespace DynamicLoadDll {
    public class Program {
        static void Main(string[] args) {
            LoadDLL(@"C:\Users\kamfu\Documents\Visual Studio 2008\Projects\test\Debug\test.dll", "Print");
            Console.Read();
        }


        
        [UnmanagedFunctionPointer(CallingConvention.Cdecl)]
        /// <summary>
        /// 函数指针
        /// </summary>
        /// <param name="a"></param>
        /// <param name="b"></param>
        /// <returns></returns>
        delegate int MethodName(int a ,int b);

        public static void LoadDLL(params object[] _params) {

            //1. 动态加载C++ Dll
            int hModule = NativeMethod.LoadLibrary((string)_params[0]);
            if (hModule == 0) return;

            //2. 读取函数指针
            IntPtr intPtr = NativeMethod.GetProcAddress(hModule, (string)_params[1]);

            //3. 将函数指针封装成委托
            MethodName dynamicFunction = (MethodName)Marshal.GetDelegateForFunctionPointer(intPtr, typeof(MethodName));
            int c =1     ;int d = 1; 
            int r= dynamicFunction( c,  d);

        }
    }

    }


****************************************************************************************
// test.cpp : 定义 DLL 应用程序的导出函数。
//

#include "stdafx.h"

extern char ;

extern "C" __declspec(dllexport) int Print(int  ,int  );

int Print(int a,int b)
 {
	 
	return a+b;
}



****************************************************************************************
````````