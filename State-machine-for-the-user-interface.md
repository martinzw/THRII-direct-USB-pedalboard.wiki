The 6 foot buttons 
* +1
* -1
* +10
* -10
* PATCH
* SOLO

in conjunction with the possibility of modifying paramaters directly on the THRII
and with a different count of patches being available on SD-card or in Flash-Memory
allow a lot of states, in which the user interface can be.

It was an difficult but important task for me, to not only think of the "normal" and common pathes through the possible states,
but also to consider all the other situations, that can occure.

One "common" path could be:
* Boot up and reach "actual local settings"
* press "+1" / "-1", "+10" / "-10" to preselect a patch
* press "PATCH" to activate the preselected patch
* press "+1" / "-1", "+10" / "-10" again to preselect a different patch
* press "PATCH" again to activate the different preselected patch

But what should happen, if you e.g. use this path:
* Boot up and reach "actual local settings"
* press "PATCH" without having preselected a number before (=> preselected should be 0 in this case)
* press "SOLO" activating an available "dedicated" solo fitting to the active patch
* press "+1" / "-1", "+10" / "-10" while solo is still active
* press "PATCH" again

Should we reach the newly preselected patch now or (because SOLO was still activated) directly proceed to its solo mode?
(In this case, I decided to go to the patch, not to its solo)

As a lot of decisions like this had to be made, I created a [state diagram](State_Diagramm1.pdf) of the modes:

<img alt="State Diagram of the User Interface" src="https://github.com/martinzw/THRII-direct-USB-pedalboard/blob/main/State_Diagramm1.png" width="640">




