Argument | Short | Input (Example) | Explanation
:---- | :---: | :---: | :---
--background | -bg | N/A | Will run the program with stdout to a logfile instead of into terminal.
--autocrack | -ac | N/A | Will execute autocrack.sh once infiltration is successful. Fill it with custom commands, such as [these.](https://github.com/Evanito/Pifiltrator/wiki/autocrack.sh#examples)
--interface | -i | Interface (wlan0) | Choose which interface to use and override auto-selection.
--testmode | -test | N/A | Will skip check for internet and will always attempt to crack nearby APs.
--address | -addr | Email (recepient@gmail.com) | Email address to receive success notification email.
--username | -usr | Email (sender@gmail.com) | Email address to send notification email from, Gmail strongly recommended.
--password | -pass | Password (password1234) | Password for email to send notification email.
--wpaattack | -wpa | N/A | Enables slower WPA sniffing and cracking technique as last resort. (Requires dictionary)
--dictionary | -dict | Dictionary (/root/rockyou.txt) | Dictionary file to use with wpa attack.
--update | N/A | N/A | Updates program from stable branch of Github once infiltration is successful. Will then restart and resume other operations including autocrack.
--noreboot | N/A | N/A | Program won't restart computer to cycle a bad run. Not recommended in practice, but useful when testing.
***
