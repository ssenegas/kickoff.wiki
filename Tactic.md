The tactic position players depending on position of the ball on the pitch irrespective as to which side had the possession of the ball.

## Details ##

The pitch is divided in 12 areas like this 

![tacticregions](http://openkickoff.googlecode.com/files/tacticregions.png)

During the game, depending on the ball location on the pitch, each players knows his home location.

Since Final Whistle players movements depend on the ball position and whether the team is attacking or defending. Which gives more game strategy. 

## Internal structure ##

Here is a detail about internal structure of player manager original .tac files
Tactic data is stored as 10 x 80 bytes

There are only 10 players because the goalie does his own thing. 

XY coordinates when were to stand on the pitch, the unit is pixels, with 0,0 at the top left corner flag.
After that follows where the player should stand during corners, kick offs etc.
The tactic description seems to be after the fisrt 800 bytes

As an example, reading the 5-3-2.tac gives the following results

	Loading tactics file: 5-3-2.tac
	playerIndex:1
	426, 12, 498, 387, 540, 747, 468, 1209, 480, 39, 618, 306, 648, 639, 642, 960, 432, 6, 726, 264, 786, 627, 780, 936, 666, 345, 660, 336, 636, 339, 624, 438, 426, 1, 432, 1020, 486, 1, 810, 1350
	playerIndex:2
	456, 6, 186, 261, 138, 639, 132, 927, 450, 27, 306, 312, 294, 609, 276, 969, 468, 12, 414, 390, 360, 753, 432, 1212, 276, 342, 276, 342, 324, 348, 258, 450, 450, 1, 102, 1350, 462, 1, 480, 1020
	playerIndex:3
	348, 78, 318, 276, 432, 660, 348, 984, 498, 24, 492, 318, 516, 579, 504, 810, 546, 60, 498, 327, 630, 582, 576, 954, 528, 339, 528, 339, 558, 288, 492, 501, 444, 42, 162, 1380, 468, 42, 750, 1380
	playerIndex:4
	486, 6, 372, 183, 438, 456, 438, 654, 486, 12, 450, 273, 462, 438, 468, 630, 492, 6, 510, 210, 486, 426, 468, 696, 480, 255, 480, 255, 474, 255, 474, 363, 474, 1, 504, 744, 438, 1, 408, 744
	playerIndex:5
	444, 6, 414, 324, 294, 570, 348, 756, 438, 6, 396, 315, 390, 579, 408, 807, 438, 6, 600, 276, 504, 648, 384, 894, 414, 339, 414, 339, 402, 291, 414, 492, 498, 1, 426, 744, 414, 1, 486, 744
	playerIndex:6
	132, 72, 594, 633, 588, 1059, 576, 1281, 576, 237, 708, 561, 684, 1104, 702, 1197, 732, 168, 786, 507, 804, 894, 774, 1215, 810, 513, 810, 513, 702, 636, 744, 684, 180, 18, 390, 1254, 732, 18, 894, 1380
	playerIndex:7
	174, 144, 234, 510, 210, 897, 252, 1212, 462, 189, 486, 471, 468, 792, 582, 1272, 744, 72, 678, 510, 702, 897, 684, 1203, 462, 660, 444, 522, 456, 627, 456, 678, 348, 228, 456, 1356, 564, 228, 456, 1356
	playerIndex:8
	354, 246, 210, 762, 228, 1110, 456, 1272, 444, 534, 462, 627, 456, 1026, 336, 1257, 516, 321, 702, 762, 684, 1110, 468, 1269, 510, 678, 486, 576, 516, 816, 486, 894, 558, 216, 492, 1386, 354, 216, 420, 1386
	playerIndex:9
	456, 621, 432, 924, 462, 1245, 468, 1332, 456, 717, 468, 891, 462, 1263, 450, 1293, 456, 621, 480, 924, 450, 1245, 456, 1332, 408, 678, 414, 576, 390, 816, 432, 888, 456, 516, 480, 1368, 456, 516, 432, 1368
	playerIndex:10
	120, 213, 138, 513, 120, 888, 132, 1209, 348, 246, 186, 558, 246, 1113, 234, 1200, 828, 162, 324, 642, 324, 1074, 366, 1296, 114, 522, 114, 522, 246, 636, 168, 693, 180, 42, 18, 1380, 732, 42, 522, 1254

In open  kick off, this format as been replaced by a normal xml file

	<?xml version="1.0" encoding="UTF-8"?>
	<tactic version="1.0" name="5-3-2" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
		<player shirt="2">
			<region name="area1">
				<x>426</x>
				<y>12</y>
			</region>
			<region name="area2">
				<x>498</x>
				<y>387</y>
			</region>
			<region name="area3">
				<x>540</x>
				<y>747</y>
			</region>
			<region name="area4">
				<x>468</x>
				<y>1209</y>
			</region>
			<region name="area5">
				<x>480</x>
				<y>39</y>
			</region>
			<region name="area6">
				<x>618</x>
				<y>306</y>
			</region>
			<region name="area7">
				<x>648</x>
				<y>639</y>
			</region>
			<region name="area8">
				<x>642</x>
				<y>960</y>
			</region>
			<region name="area9">
				<x>432</x>
				<y>6</y>
			</region>
			<region name="area10">
				<x>726</x>
				<y>264</y>
			</region>
			<region name="area11">
				<x>786</x>
				<y>627</y>
			</region>
			<region name="area12">
				<x>780</x>
				<y>936</y>
			</region>
			<region name="corner1">
				<x>666</x>
				<y>345</y>
			</region>
			<region name="corner2">
				<x>660</x>
				<y>336</y>
			</region>
			<region name="corner3">
				<x>636</x>
				<y>339</y>
			</region>
			<region name="corner4">
				<x>624</x>
				<y>438</y>
			</region>
			<region name="kickoff_own">
				<x>426</x>
				<y>1</y>
			</region>
			<region name="kickoff_def">
				<x>432</x>
				<y>1020</y>
			</region>
			<region name="goalkick_own">
				<x>486</x>
				<y>1</y>
			</region>
			<region name="goalkick_def">
				<x>810</x>
				<y>1350</y>
			</region>
		</player>
    (...)