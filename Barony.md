A Barony is a type of Actor in Foundry.  Information is split across a number of tabs.

<img width="595" alt="image" src="https://github.com/user-attachments/assets/82977b14-36aa-48ca-a145-8f5f5f567b29" />

# Header Section
You enter than name of the Barony at the top of the sheet.  You can also change the default image for the Barony by clicking on it.

# Details Tab
* County - enter the name of the County the barony is part of
* Leige Lord - enter the name of the Lord to whom the barony owes fealty
* Year Assized - enter the year the barony was last assized (ownership was transferred)
* Assized Rent - enter the amount of the assized rent
* Income - this is your income from Improvements (see the Improv tab) - it is calculated for you.
* Standard of Living
  * Magnificent Cost - this is calculated for you and sets the cost in £ needed to maintain a magnificent standard of living)
  * Amount spent - enter the amount spent on maintaining your standard of living - if this is less than the calculated cost you will get a warning icon appear
* Army cost - this is the cost of your army and is calculated for you (see the Mesnie tab)
* Baronial expenses - this is the basic cost of running your barony and is calculated for you
* Folk cost - whilst the basic costs of the people in the barony are covered in the Baronial expenses this is the calculated cost of those additional people hired or where their skills are above 15 (see the People tab)
* Privy Income - this is your net privy income from the Barony - callculated from the values above.
* Caput Major - enter the name of the main castle for the barony - the DV (Defensive Value) is calculated for you (see the Improv tab).  A tooltip gives you a bit more information about how this breaks down.
* Managed by:  If someone other than your character is managing the estate you can either drop a Character or NPC on the sheet or choose one of the barony retinue (see the People tab).  An Actor will take precendence over a member of the barony retinue.  The appropriate Stewardship skill will be shown if you make one of these choices.  If you have added a Character or NPC you can click the "eye" icon to view the relevant Actor sheet or the "delete" icon to remove them.

<img width="593" alt="image" src="https://github.com/user-attachments/assets/1b901d19-668f-4572-8c42-87a0a698e1ee" />

# Improv(ements) Tab
Drag and drop the appropriate Estate Improvements on the tab.  You can only add Baronial Improvements or Defensive to a Barony.

## Improvements
The first table lists the non-defensive improvements added.  The name and type of the improvement is listed.  If the Improvement generates income, was added after the Year Assized and is not 'Ruined' or 'Unavailable' then income is shown (those added before the Year Assized no longer generate separate income as it should be included in the Assized Rent).  The Status of the Improvement is then shown.  The 'eye' icon opens the Improvement sheet and double clicking the 'broom' will remove the improvement

## Defenses
All the defensive improvements are listed in the second table group by defensive ring (Town Walls, Outworks, Outer Bailey, Inner Bailey, Motte and Stronghold).  The Baileys, Motte and Stronghold are sub-divided in to three sub-groups for those fortifications with multiple bailies etc).  See Defensive Improvements for more information.
The DV is then shown along with the Status of the defensive improvement, assuming the status is "Maintained" or "Unmaintained".  
The DV is then summed by defensive ring and shown in the DV below the table.  There is a tooltip that provides a bit more information.

DVs for multiple Outer Bailiess, Inner Bailies, Mottes and Stronholds are seperated with a "-".  And remember that where a Motte includes a "Motte" improvement (not a Double or Triple Motte) then the value of the relevant Stronghold is addedd to the Motte DV (i.e. Stronghold1 is added to Motte1, Stronghold2 is added to Motte2) etc.

The "Motte" improvement needs the PID of "i.manorImp.motte" to be classed as a Single Motte.

<img width="593" alt="image" src="https://github.com/user-attachments/assets/f4c3e5f2-fa9b-47fc-9dac-8b9b094598f5" />



