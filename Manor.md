A Manor is a type of Actor in Foundry.  Information is split across a number of tabs.

<img width="591" alt="image" src="https://github.com/user-attachments/assets/c584b484-e7ce-4b0e-a051-c4ca518f6dbb" />

# Header Section
You enter than name of the Barony at the top of the sheet.  You can also change the default image for the Barony by clicking on it.

# Details Tab
* Year Assized - enter the year the barony was last assized (ownership was transferred)
* Assized Rent - enter the amount of the assized rent (this will normally be the Current Value at the point of transfer)
* Current Valie - this is the current value of the estate, use it to enter the new Assized Rent when the Manor is transferred.
* Income - this is your income from Improvements (see the Improv tab) - it is calculated for you.
* Annual Cost - this is the annual cost (not the build cost) of the various Improvements on the manor
* Army cost - this is the cost of your army and is calculated for you (see the Mesnie tab)
* Folk cost - this is the cost of your manor folks and is calcualted for you.  It includes the additional costs where their skills are above 15 (see the People tab)
* Privy Income - this is your net privy income from the Barony - callculated from the values above.
* Defensive Value - the DV is calculated for you (see the Improv tab).  A tooltip gives you a bit more information about how this breaks down.
* Managed by:  If someone other than your character is managing the estate you can either drop a Character or NPC on the sheet or choose one of the manor folk (see the People tab).  An Actor will take precendence over a member of the manor's retinue.  The appropriate Stewardship skill will be shown if you make one of these choices.  If you have added a Character or NPC you can click the "eye" icon to view the relevant Actor sheet or the "delete" icon to remove them.

<img width="590" alt="image" src="https://github.com/user-attachments/assets/5a86f087-79a8-4800-a837-e3178bdede78" />

# Improv(ements) Tab
Drag and drop the appropriate Estate Improvements on the tab.  You can only all improvements except Baronial Improvements to a manor.

When a new manor is created any Estate Improvements that are flagged as "Starting Improvements" are automatically added.  See "Estate Improvements" for more details.

## Improvements
The first table lists the non-defensive improvements added.  The name and type of the improvement is listed.  If the Improvement generates income, was added after the Year Assized and is not 'Ruined' or 'Unavailable' then income is shown (those added before the Year Assized no longer generate separate income as it should be included in the Assized Rent).  The Status of the Improvement is then shown.  The 'eye' icon opens the Improvement sheet and double clicking the 'broom' will remove the improvement

## Defenses
All the defensive improvements are listed in the second table group by defensive ring (Town Walls, Outworks, Outer Bailey, Inner Bailey, Motte and Stronghold).  The Baileys, Motte and Stronghold are sub-divided in to three sub-groups for those fortifications with multiple bailies etc).  See Defensive Improvements for more information.
The DV is then shown along with the Status of the defensive improvement, assuming the status is "Maintained" or "Unmaintained".  
The DV is then summed by defensive ring and shown in the DV below the table.  There is a tooltip that provides a bit more information.

DVs for multiple Outer Bailiess, Inner Bailies, Mottes and Stronholds are seperated with a "-".  And remember that where a Motte includes a "Motte" improvement (not a Double or Triple Motte) then the value of the relevant Stronghold is addedd to the Motte DV (i.e. Stronghold1 is added to Motte1, Stronghold2 is added to Motte2) etc.

The "Motte" improvement needs the PID of "i.manorImp.motte" to be classed as a Single Motte.

<img width="591" alt="image" src="https://github.com/user-attachments/assets/6c32cc60-cc82-40e5-849d-12fbcc0b7d15" />

# Mesnie Tab
This tab lists your army by troop type.
Ent - is the calculated number of troop you are entitled to based on the Assized Rent
Emp - enter the number of troops you wish to employ.  .
Total - this is the total number of troops
Cost Per - this is the cost to hire each additional troop.
Total Cost - this is the cost to hire the relevant number of troops.

The footer of the table shows the total number of troops and the total cost.

<img width="590" alt="image" src="https://github.com/user-attachments/assets/0c51a866-142c-4a27-bfd1-8c40f429437c" />

# People Tab
This is the Manors retinue.  The table shows, for each person, their name, what type of Background Character they are and their cost.  The cost includes the base cost plus the additional cost of having a skill rating over 15.

You can view the person's Sheet by clicking on the eye icon and you can remove them by double clicking the broom icon.

It should be noted that the skill scores are not held on the Background Character sheet (they show the starting variable score such as 2D6+5) - they are actually stored as skills in the manor (in Foundry terms) but they are linked to the relevant Background character.   Deleting the background character will delete all linked skills, but deleting the skills will not delete the character.

<img width="588" alt="image" src="https://github.com/user-attachments/assets/1a76d91f-4351-4bff-908c-ef0ce5dd15ec" />

# Skills Tab
This list of skills is made up of the skills the various Background Characters on the **People Tab** have.  As the Background Characters are added the skills are automatically added and the skill score is rolled.

The list shows the skill name (click on in to make a Skill Roll, using CTRL or ALTto make Fixed Opposed or Opposed rolls), the Background Character the skill is linked to, the skill score and an XP box you can toggle on/off to allow for Skill Improvement rolls.  The "eye" icon will open the Skill sheet and double clicking the "broom" icon will delete the skill.  Deleting the skill does not delete the linked Background Character.

Altering the skill score will automatically update the cost of the Background Character for high value skill scores.

You can add skills directly to the Manor using drag and drop.  These skills are not linked to a Background Character and will not incur a cost.  Whilst we don't anticipate this being used often it may be required if you want a specific skill made available,

<img width="590" alt="image" src="https://github.com/user-attachments/assets/9326e44b-b332-4a1f-ab01-6809e52fe399" />

# Map Tab
The map tab has an image which you can use to show the Manor.  Click on the image to change it

# Notes Tab
Contains a text box you can add notes about the Manor to.

# GM Tab
Only visible to the GM.  They can add notes about the Manor that they don't want players to see.

**Remember** to change the Ownership of the Manor actor in Foundry to allow the relevant players access to the Manor sheet

