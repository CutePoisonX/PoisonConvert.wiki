When you start the program the first time, you can either use the provided configuration file (located in the 'Config-files'-folder) and settings-file or start the program without any of them. In the second case, you will get a warning that PoisonConvert does not find the files. This is normal behaviour. If you want to use the provided files, make sure to place them in the same folder as the executable is (there is no option to configure another path to those files yet). The default config-file is 'EmptyConfig'. You should get no warning when executing the program with the provided files.

While converting, PoisonConvert creates the following two temporary files in the same location as the executable:

"poisonXfileslist" - contains filenames of the movies
"poisonXprobelist" - contains parameters of the file that is processed now

Make sure that there are no other files with one of these two filenames in the same directory as the executable. Otherwise they will be overwritten!

To go straight to the main-screen, you can start PoisonConvert as followed.
If you are in the same folder as the executable:
`./poisonconvert`

From within any folder:
`[path to PoisonConvert-folder]/poisonconvert`

To directly start a conversion with a specified config-file, add the parameter 'start' to  the program:
`./poisonconvert start`

To start a conversion with other config files, add the filenames of the config-files as parameters. The program will process one after the other:
`./poisonconvert [config-file 1] [config-file 2] ...`

To get the version of the program, type:
`./poisonconvert version`

As you see, you should not name a config-file 'version' or ‘start‘.