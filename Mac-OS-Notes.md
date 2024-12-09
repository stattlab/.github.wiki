###### MacOS

##### Updates

After every update, you probably need to reinstall the MacOS Developer
Tools. They contain compilers and such, very important and no code will
compile, cmake won\'t work etc. To update execute *xcode-select
\--install* in a terminal.

If you are compiling code, make sure to delete all old leftover files in
*build* folders (*\*.o* files etc).

===== Terminal Permission denied & Operation not permitted ====

- Operation not permitted: give Terminal full disk access: [https://osxdaily.com/2018/10/09/fix-operation-not-permitted-terminal-error-macos/](https://osxdaily.com/2018/10/09/fix-operation-not-permitted-terminal-error-macos/)\
- Permission denied: execute command with `*`sudo`*` in front. Be careful. `

##### Get gdb to work  

The linux debugger gdb is not working on mac. It will complain about
\"(please check gdb is codesigned - see taskgated(8))\". Here are the
steps to fixing it:

` - First, you need to create a certificate under "Keychain accsess ->Keys" (I called it gdb-codesign, copied an existing one, and I made a public and a private one, all applications can accsess) 
` - Then you need to save a file called 'gdb.xml' somewhere, I put mine in `**`~./config/`**`. The content is as follows:  
` ``<code>`{=html}

<?xml version="1.0" encoding="UTF-8"?>

\<!DOCTYPE plist PUBLIC \"-//Apple//DTD PLIST 1.0//EN\"
\"<http://www.apple.com/DTDs/PropertyList-1.0.dtd>\"\>
`<plist version="1.0">`{=html} `<dict>`{=html}

`   ``<key>`{=html}`com.apple.security.cs.allow-jit``</key>`{=html}\
`   ``<true/>`{=html}\
`   ``<key>`{=html}`com.apple.security.cs.allow-unsigned-executable-memory``</key>`{=html}\
`   ``<true/>`{=html}\
`   ``<key>`{=html}`com.apple.security.cs.allow-dyld-environment-variables``</key>`{=html}\
`   ``<true/>`{=html}\
`   ``<key>`{=html}`com.apple.security.cs.disable-library-validation``</key>`{=html}\
`   ``<true/>`{=html}\
`   ``<key>`{=html}`com.apple.security.cs.disable-executable-page-protection``</key>`{=html}\
`   ``<true/>`{=html}\
`   ``<key>`{=html}`com.apple.security.cs.debugger``</key>`{=html}\
`   ``<true/>`{=html}\
`   ``<key>`{=html}`com.apple.security.get-task-allow``</key>`{=html}\
`   ``<true/>`{=html}

`</dict>`{=html} `</plist>`{=html}

` ``</code>`{=html}\
` - Then, type the following commands into the terminal: 
` ``<code>`{=html}\
` sudo killall taskgated 
` codesign -fs gdb-codesign "$(which gdb)" 
` echo "set startup-with-shell off" >> ~/.gdbinit 
` codesign --entitlements ~/.config/gdb.xml -fs gdb_codesign /usr/local/bin/gdb 
` ``</code>`{=html}

This should fix it.

Stack Overflow posts:

- [https://stackoverflow.com/questions/18423124/please-check-gdb-is-codesigned-see-taskgated8-how-to-get-gdb-installed-w/20048346](https://stackoverflow.com/questions/18423124/please-check-gdb-is-codesigned-see-taskgated8-how-to-get-gdb-installed-w/20048346)\
- [https://sourceware.org/gdb/wiki/BuildingOnDarwin](https://sourceware.org/gdb/wiki/BuildingOnDarwin)


## Make Mac Terminal utilities behave more like Linux

on Linux `ls -la Folder` and `ls Folder -la` work the same way, very convinent. On mac, it doesn't! To make these "core-utilities" behave more the same:

[https://apple.stackexchange.com/questions/69223/how-to-replace-mac-os-x-utilities-with-gnu-core-utilities](https://apple.stackexchange.com/questions/69223/how-to-replace-mac-os-x-utilities-with-gnu-core-utilities) 
