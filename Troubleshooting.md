# Troubleshooting

1. Have your got the correct plugin installed? My plugin is called SecretParser.cs and is currently on version 1.0.3.7. You can check the plugins by looking at the ACT Plugins tab. Click on SecretParser.cs and it will show you the version in the Plugin Info box. If you don’t have the right version then download it from here. You install the plugin by pressing the Browse button on the Plugin tab, navigate to the file you just downloaded and press the Add/Enable Plugin button.

2. Have you got combat logging enabled on SWL? If you have then there should be a file called something like CombatLog-2013-01-20_1458.txt in your SWL game folder. The date and time change everytime you start combat logging. If this file doesn’t exist then you must turn combat logging on in SWL. This is done by entering the chat command “/logcombat on”. You need to remember to do this each time you login for ACT to work.

3. Is ACT pointing at the correct combat log location? You can see the logfile ACT is reading by looking at the Miscellaneous section in the Options tab. If the log file is wrong then press the Open Log button and navigate to the correct file.

4. Have you got a Scripts directory in SWL? For the ACT plugin in-game scripts to work you need to create a folder called Scripts in the main SWL game folder. This should be the same folder that SWL creates the combat log files.

5. Are the plugin options correctly enabled? Go to the Options tab and select the Secret Parsing/General area. Make sure the Language drop down is correct for your SWL client. Make sure the two Export results items are checked. I’d also recommend keeping the Auto update item checked so you get future features/bug fixes.  If you have the TSWACT addon installed then make sure the “Enable TSWACT Addon features” item is checked.

6. Have you set the correct character name? Go to the Options tab and the Data Correction/Miscellaneous section. Set the Default character name text box to be your main SWL character’s name and press Apply.

7. Have you enabled Crit, Glance, etc for viewing in SWL?  Go to the Options tab and the Main Table/Encounters section.  Go to the Combatant View Options entry and select all the columns you wish to see.  Now go to the DamageType View Options entry and again select all the columns you wish to see.

   7.1.If you use the TSWACT in-game addon go to step 7.2. otherwise go to step 7.1.

   7.2.Have you got the encounter timer enabled? Go to the Options tab and the Main Table/Encounters/General section. Make sure the “Number of seconds to wait after…” entry is checked and the number box to its right contains the value 6. Makes sure the “Use an internal timer to count….” entry directly below is also checked.  Go to step 8.

   7.3.Have you got the encounter timer enabled? Go to the Options tab and the Main Table/Encounters/General section. Make sure the “Number of seconds to wait after…” entry is checked and the number box to its right contains the value 120. Makes sure the “Use an internal timer to count….” entry directly below is also checked.

8. Are you removing encounters where you weren’t present? Go to the Options tab and the Main Table/Encounters/Encounter Culling section. Make sure the “Cull all encounters marked “Encounter” (no allies)” entry at the top is checked.

9. If you have the TSWACT addon installed then you can check that the TSWACT addon is working by opening the ClientLog.txt file in your SWL game folder in Notepad.exe.  You should be able to see a line like the following:

`[2013-02-09 15:28:48Z #6952] [ID:0] ERROR: Scaleform.TSWACT - TSWACT Loaded for |Boorish|`

Ignore the fact it is an ERROR.