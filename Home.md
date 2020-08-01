Welcome to the ConundrumHunt wiki!

ConundrumHunt is a word scramble and Minecraft item hunt game. Games mostly last between 3 and 8 minutes (with buffs and gifted tools). 
The first part of the game requires you to unscramble the 9 letters into a word. Once you have the correct solution you will be free to hunt down Minecraft items whose item name contains the letters of the conundrum word.
Each letter of the alphabet has one of four configurations, allowing you to make the game easier or harder.
The four settings are FIRST, SECOND, ANY or WILDCARD.

FIRST - match the first letter in any of the FIRST TWO Minecraft item name words                  
         e.g. MILK_BUCKET can be used for M or B                                                   
         e.g. BLACK_CONCRETE_POWDER can be used for B or C (BUT NOT P)   

SECOND - match the second letter in any of the FIRST TWO Minecraft item name words                
         e.g. BLAST_FURNACE can be used for L or U                                                 
         e.g. BRAIN_CORAL_BLOCK can be used for R or O (BUT NOT L)   
                              
ANY - match any letter in any of the Minecraft item name words                                    
         e.g. LILY_PAD can be used for all letters within lily & pad                               
             WHITE_CONCRETE_POWDER can be used for all letters within white, concrete & powder  
   
WILDCARD - automatic match for any letter when using a wildcard item (these items set in wildcards config file)              
           LETTERS SET TO WILDCARD WILL ALSO CHECK FIRST & SECOND LETTER     

There is a configurable limit to the amount of wildcard items that can be used. However, the following uses of wildcard items won't count towards the wildcard limit
1. wildcard items used on letters set to wildcard (in lettersConfig file)
2. wildcard items used to match on first letter when the letter is set to first (in lettersConfig file)
3. wildcard items used on match on second letter when the letter is set to second (in lettersConfig file)
4. wildcard items used on match on any letter when the letter is set to any (in lettersConfig file)

Playing the game:
Right click the provided Beacon to bring up the game board. Whilst solving the conundrum you can move the letter tiles around. Once solved those letters will be locked.
To answer the conundrum type the command /con CONUNDRUM (if the answer is CONUNDRUM).
Take a look around from your platform and jump off (fall damage is negated) and start collecting items. Place your matching items below the letter (hover over each letter to see the configuration setting for that letter). Close the game board and reopen by right clicking the beacon to check your progress. Redstone and Redstone Blocks will flag an ummatched or banned pairing. Again, hover over the Redstone item for more info. 
Emeralds denote a match, diamonds denote a wildcard match and a diamond block denotes matching a wildcard letter with a wildcard item.
When you have matched all letters close and reopen the game board to update and win the game.

Commands:
type /ch help to see the list of commands
/ch help - shows the help menu
/ch setup - setup a game of Conundrum Hunt
/ch join - join the game
/ch begin - start the game usable only by the person who setup the game
/ch players - view the players who have joined
/ch leave - leave the game
/ch end - prematurely end the game usable only by the person who setup the game
/ch view [PLAYERNAME] - see the board of another player
/ch up - elevate yourself for a better view
/ch wc - view the wildcard items
/ch surrender - give up and start receiving hints usable only by the person who setup the game
/ch gb - give yourself a new beacon
/con [SOLUTION] - enter your solution for the conundrum
/ch ad [player] [3 or 5] - usable only by the person who setup the game to give players a 3 or 5 letter head start
/ch clearscores - reset games won to 0, displayed it player tab menu
Configuration:
The configuration files have a lot of options and are explained in their headers so take a look after starting up the mod at which point they will be copied over. Be sure when altering Minecraft item names they are valid.
