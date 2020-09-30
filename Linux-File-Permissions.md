To add groups to the system I used the command "groupadd [name of group]"
To add new users to the system, I used the command " useradd [name of user]"
After that is complete, the users password must be changed using the "passwd" command.

After creating users and groups, the users must be moved into their corresponding groups. This can be accomplished by using the "usermod -a -G [name of destination group] [user name]

After this is done, navigation to each directory, which are created by the command "mkdir" is achieved by using the "cd" command. When in a directory, a new file can be created by using the "vi [name of file" command to bring up the vim editor in which text can be written. 