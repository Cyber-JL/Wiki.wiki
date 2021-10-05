### Creating a User Policy
1. In server manager go to tools and select Group Policy Management
2. Drop down the SYS255 folder
3. Rigth-click the SYS255 folder
4. Select Create a GPO in this domain . . .
5. Click on the GPO that was just created 
6. Add the custom-desktop(JUDE\custom-desktop) group created earlier to the Security Filter
7. Remove Authenticated Users from the Security Filter
8. Press ok when Group Policy Management notice comes up
9. Add Domain Computers
10. Click the Delegation tab, then Advanced
11. Uncheck Apply Group Policy, Select Deny
12. Press Apply and Ok
13. on the far left, right-click the sys255-desktop GPO and click edit

Continues here [[Nuking the Recycle Bin]]