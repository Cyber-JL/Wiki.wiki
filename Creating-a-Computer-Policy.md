### Disable Last Login
1. Create and Link a new GPO within the SYS255\Computers OU called DisableLastLogin
2. Under Computer Configuration drop-down policies then windows settings then security settings
3. Click on Security Options
4. Choose Interactive logon: Don't display the last signed-in 
5. Enable it

* in power shell write the following commands
1. gpupdate /force
2. gpresult /scope computer /r
