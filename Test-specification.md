## Test Strategy
The app will be tested manually by going through scenarios and checking if your result matches the expected result defined in the test case.

## Manual Test Specification

| ID  | Input | Expected Result |
|-----|-------|-----------------|
|TC1.1: Start new game|Click "Start Game" Button|"New game started!" In combat log. Combatants are loaded.|
|TC1.2: Cannot start new game while game is already running|Click "Start Game" Button while game is already running|Nothing happens, Current game continues running|
|TC2.1: Player attacks enemy successfully|Click "Attack" button during player's turn while game is running|Combat log shows "Hero attacked goblin for X damage". Goblins hp decreases by X amount. HP Number updates on screen. Turn shifts to AI. Round number increases.|
|TC2.2: Cannot attack during enemy turn|Click "Attack" button during opponent's turn|No attack happens.|
|TC3.1: Player defends|Click "Defend" during players turn|Combat log shows "Hero is defending". "Defending" indicator shows on players card. Turn shits to AI. Round number increases.|
|TC3.2: Cannot defend during enemy turn|Click "Defend" during opponent's turn|No action taken.|
|TC4.1: AI Attacks player|Press "Attack" on your turn and confirm that AI acts after you|Combat log shows "Goblin attacked Hero for X damage". Hero's HP decreases by X amount. Hero health value updates. Turn shifts back to player.|
|TC5.1: Player wins by defeating enemy|Attack until Goblin has 0 HP left|You win! message in combat log. Goblin card becomes greyed out.|
|TC6.1: Player loses when HP reaches 0|Click "Defend" until Hero's hp reaches 0|Combat log shows "you lose" message. Hero card becomes greyed out.|
|TC7.1: Restart Game after completion|Follow either TC5.1 or TC6.1 until completion and click the "Restart Game" button|Game starts over with rounds reset to 0, units back at max HP and the unit with highest speed gets to act first.|
|TC8.1: Attacks can miss|Click "Attack" until you get a miss message|Combat log shows "Hero attacked Goblin but missed". Goblin HP unchanged.|
|TC9.1: Defending reduces damage taken|Click "Defend" during players turn and "Attack" on your next turn|Damage taken when defending should be lower than damage taken when not defending|

## Test Report
* Date: 2025-11-23
* Test Environment: Brave on windows 11

### Test Results:
| Case  | Result |
|-------|--------|
|TC1.1|PASS|
|TC1.2|PASS|
|TC2.1|PASS|
|TC2.2|PASS|
|TC3.1|PASS|
|TC3.2|PASS|
|TC4.1|PASS|
|TC5.1|PASS|
|TC6.1|PASS|
|TC7.1|PASS|
|TC8.1|PASS|
|TC9.1|PASS|
