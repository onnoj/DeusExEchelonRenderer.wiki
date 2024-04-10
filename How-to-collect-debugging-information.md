# Collecting the log files
1. Find your Deus Ex installation folder. In Steam, right click 'Deus Ex', then click 'Manage' -> 'Browse Local Files'.
2. Go to the 'System' folder.
3. The RTX Remix log files are "d3d9.log" and "DeusEx_d3d9.log". There's also a NvRemixBridge.log in the .trex folder.
4. Find the DeusEx.log file:
4. 1. If you're using Kentie's Deus Exe launcher, this log file will be in your 'Documents\Deus Ex' folder. Quick way to access would be to press Windows+R (run) and enter: `"%UserProfile%\Documents\Deus Ex\System"`
4. 2. If you're using the default executable, then the log file should be in your Deus Ex System folder from step 1.

# Collecting a memory dump
1. Reproduce the issue; if you get a crash or error dialogue, then __do not press OK__. Instead, use key combination alt-tab or ctrl+shift+esc.
1. Open the Windows Task Manager and browse to the 'Processes' tab.
2. Find DeusEx.exe, right click it, and click 'Create Memory Dump'.
3. Browse to the location
4. Use 7-zip or Winrar or anything to compress the resulting .dmp file into a smaller file.
5. If the file is still too big to attach to your Github issue, you can use Drop Box, Microsoft OneDrive, Google Drive, or a similar service and share the link in your issue.