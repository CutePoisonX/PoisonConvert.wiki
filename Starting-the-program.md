When you start the program the first time, you can either use the provided configuration file (located in the 'Config-files'-folder) or start the program without any of them. In any case, you will get a warning that PoisonConvert does not find the files - please provide the path to the config-files in the settings. Also, you will see a message that the settings-file was created in /opt/etc/. This is normal behaviour.

While converting, PoisonConvert creates the following two temporary files in /opt/tmp/:

"poisonXfileslist" - contains filenames of the movies

"poisonXprobelist" - contains parameters of the file that is processed now

To go straight to the main-screen, you can start PoisonConvert with:
`poisonconvert`

To directly start a conversion with a specified config-file, add the parameter 'start' to  the program:
`poisonconvert start`

To start a conversion with other config files, add the filenames of the config-files as parameters. The program will process one after the other:
`poisonconvert [config-file 1] [config-file 2] ...`

To get the version of the program, type:
`poisonconvert version`