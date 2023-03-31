Once you are done installing Xilinx ISE in linux you will not find any icons to start Xilinx ISE
## How to open Xilinx ISE ?
To open Xilinx ISE is to source the settings64.sh file in the terminal.
The command is as follows

**source /opt/Xilinx/14.7/ISE_DS/settings64.sh**

This command is followed by **ise**.

This opens Xilinx ISE

This process should be done every time to open ISE. This can become quite annoying.
## Lets automate it 
### Open the bashrc file in Vim editor
Type the following command in the terminal
**_vim ~/.bashrc_**

Add the sourcing command as an alias and save it.

![Untitled (725 × 542 px)](https://user-images.githubusercontent.com/107136628/224914899-fb634357-ff17-4a83-9548-a45b7eccce84.gif)


Now Close the terminal and open it again 
We can now use the alias to source it.


![Untitled (725 × 542 px) (2)](https://user-images.githubusercontent.com/107136628/224916122-2f6bfadd-85c1-411e-b989-60e463348710.gif)


