# User stories

## Story: Items can be moved

**Scenario**: Item is highlighted  
Given: The player aims at an item  
When: The player hand is in range of the closest pickupable item  
Then: The item is highlighted  

**Scenario**: Item is picked up  
Given: The itemexists  
When: The player points at the item  
When: The player presses the pickup button  
Then: The item is attached to their hand  

**Scenario**: Placement spot is highlighted  
Given: The player holds an item  
When: Player's hand is in range of the closest placement spot  
Then: The placement spot is highlighted  

**Scenario**: Item is placed down  
Given: The player holds an item  
Given: A placement spot is highlighted  
When: The player presses the drop button  
Then: The item is placed down at the placement spot  

**Scenario**: Item is dropped  
Given: The player holds an item  
When: The player presses the drop button  
Then: The item is deattached from their hand  

## Story: Items can be contaminated

**Scenario**: Item is not initially contaminated  
Given: The item does not exist  
When: The item is created  
Then: The item is not contaminated  

**Scenario**: Item is contaminated by dropping it on floor  
Given: The player holds an item  
When: The player drops the item on the floor  
Then: The item is contaminated  

## Story: Some items can be interacted with

**Scenario**: Grabbable item can be interacted with  
Given: The player holds an item  
Given: The item is interactable  
When: The player presses the interact button  
Then: The item performs an action  

**Scenario**: Static object can be interacted with  
Given: The player isn't holding an iteam  
Given: The player is pointing at an ungrabbable object  
Given: The object is interactable  
When: The player presses the grab button  
Then: The item performs and action  

## Story: Door can be opened

**Scenario**: Door can be grabbed  
Given: The player points at a door  
When: The player grabs door  
Then: The door is loosely attached to hand  

**Scenario**: Grabbed door responds to movement  
Given: The player holds a door  
When: The player moves hand  
Then: The door is rotated accordingly  

## Story: Item-hand interaction

**Scenario**: Item can be combined with another item  
Given: There is an item in each hand  
Given: The items are close to each other  
Given: The items are combinable  
When: The player lets go of the other item  
Then: The items are combined  

**Scenario**: Item in each hand can interact with each other  
Given: There is an item in each hand  
Given: Items can interact with each other  
Given: Items are close to each other  
When: The player presses the interact button  
Then: The items perform an action together  

## Story: Floating info box

**Scenario**: Info box is created  
Given: Game is running?  
When: Info event triggers  
Then: Corresponding info box appears  

**Scenario**: Info box is dismissed by player  
Given: Info box exists  
When: Player performs a certain action  
Then: Info box disappears  

**Scenario**: Info box is dismissed by event  
Given: Info box exists  
When: Certain event triggers  
Then: Info box disappears  

## Story: Sandbox space

**Scenario**: Various objects exist to play around with  
Given: Player has not entered a mission  
When: Player spawns in  
Then: Multiple items are spawned around the player to experiment with  

**Scenario**: Player can play around outside of 'missions'  
Given: Player has not entered a mission  
When: Player handles different objects  
Then: Basic functionality of objects work

## Story: Mission timer

**Scenario**: Mission timer is started  
Given: Player is not in a mission  
When: Player starts a mission  
Then: Timer is started  

**Scenario**: Mission timer is stopped  
Given: Player is in a mission  
When: Player completes a mission  
Then: Timer is stopped
Then: Elapsed time is saved  

## Story: Scoring

**Scenario**: Player's actions are scored  
Given: Player is in a mission  
When: Player finishes a mission  
Then: Player is given a score based on their performance

**Scenario**: Score notifications  
Given: Player is in a mission  
When: Player does something significant  
Then: Player may or may not be notified of any addition/reduction of their score  


## Steps

- Preparation:
  1. Equipment selection
  2. Bottle selection
  3. Placement of equipment into tunnel
- Production:
- 1. Move equipment into production area
  2. Clean bottle cap
  3. Extract liquid with a big syringe
  4. Transfer liquid to a smaller syringe
     1. Attach luerlock-to-luerlock adapter
     2. Transfer liquid
  5. Place both syringes into sterile bags
