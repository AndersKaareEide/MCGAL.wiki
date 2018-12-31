Welcome to the MCGAL wiki!

MCGAL is a visual model checking tool for Group Announcement Logic intended to aid fledgling logicians grasp how the various operators of the logic work.



## Installation

As MCGAL is written in Kotlin, it requires Java to be installed on your computer in order to run.

Aside from this, running MCGAL should be as simple as grabbing and unzipping the latest release from
https://github.com/AndersKaareEide/MCGAL/releases

The zipped archive also contains a few example models that can be interesting to look at.



## Usage

When first starting the tool, you will see the screen below.


The models are visualized as circular states, with the propositions listed below each state. The lines between states indicate which states are considered indistinguishable, with the list of agents the relation is valid for written below each line. 

The tool features standard load/save functionality through the menu bar at the top of the window and as previously mentioned is also bundled with a few interesting models which can be loaded from here.

On the right side of the window is where you manage the agents and propositions in your model. To change the propositions which are valid in a state or the agents that consider two states indistinguishable you can ctrl-click(cmd-click on mac) any state or line.

The bottom of the window is where you can check formulas against your model. 