1. Download Latest Oracle SDK Instant Client for Windows from Official Site : [Oracle Instant Client SDK](https://www.oracle.com/database/technologies/instant-client/winx64-64-downloads.html)

2. Extract and save file in a specified directory. This time, I use this directory 
`C:/Users/BPJAMSOSTEK/instantclient/instantclient_21_6`

3. Install MinGW using chocolatey . How to install chocolatey can be found [here](https://chocolatey.org/install). Install it using PowerShell and Run with Administrator Access.
`choco install mingw -y`

4. Install pkgconfiglite using chocolatey. Install it using PowerShell and Run with Administrator Access.
`choco install pkgconfiglite`

5. Make a directory to save OCI8 Package Config file. In this time, I use this directory `C:\Users\BPJAMSOSTEK\pkg-config\`

6. Add Environment variables PKG_CONFIG_PATH using directory created before.


![image](https://user-images.githubusercontent.com/3799790/183602800-e318cdd0-8276-448a-9102-b598dd56e50d.png)

7. Make OCI8 Package Config file with these configurations

```
prefix=/usr
instantclient=C:/Users/BPJAMSOSTEK/instantclient/instantclient_21_6
libdir=${instantclient}/sdk/lib/msvc
includedir=${instantclient}/sdk/include/

Name: oci8
Description: oci8 library
Version: 21.6
Libs: -L${libdir} -loci
Cflags: -I${includedir}
```

You should specify instantclient value directory refers to directory that you create in Step 2.

8. Finish 

Don't hesitate to contact me for asking a help 