Designing interactive systems is not just about the physical design of the system itself but also understanding and choosing how the artifact is going to affect the way people work or live, knowing how the user achieve goals within constraints.

This is known as User-Centered Design and also greatly increase the quality of the final product as it tries to meet the user expectations by knowing how they interact with early-stage prototypes since the begining of the whole design process.

***

In this chapter, we summary a controlled experiment as an evaluation technique to choose between two interface styles done to 20 users with age ranging from 20-50.

# Problem

Two styles of button layout design (Crossed vs horizontal layout): which layout is easier to manage?

<p align="center">
  <img src="https://raw.githubusercontent.com/Mickyleitor/DomoticShutter/master/Docs/Figures/RollerShutterControlPanel.jpg" width=300/><img src="https://raw.githubusercontent.com/Mickyleitor/DomoticShutter/master/Docs/Figures/RollerShutterControlPanel_v1.jpg" width=300/>
</p>
<p align="center">Crossed Layout (A) ---------------------- Horizontal Layout (B)</p>

# Hyphotesis
* Users will intuitively understand the Up/Down button as Raise/Lower action and Left/Right for select the roller shutter meanwhile there will be no significatively diferences with non-daily basic tasks like configuring modes.
* The null hypothesis is that there will be no difference between horizontal and crossed layout style at all.

# Controlled experiment details

A virtual interface have been developed in Processing to test the hyphotesis, simulating the layouts (Crossed and Horizontal) with the feature to record the time elpased and number of buttons pressed.

The session starts with a brief summary of what the system do and which actions can be requested. The first displayed layout is randomized and no priorization have been made between layouts so the learning curve effect is avoid in the dataset.

<p align="center">
  <img src="https://raw.githubusercontent.com/Mickyleitor/DomoticShutter/master/Docs/Figures/GUI_Experiment.JPG" height=250/> <img src="https://raw.githubusercontent.com/Mickyleitor/DomoticShutter/master/Docs/Photos/UserExperiment.jpg" height=250/>
</p>

**Independent variables**

The options layout. We have two alternatives: Crossed Layout (A) vs Horizontal Layout (B).

**Dependent variables**
* The number of buttons pressed to perform the requested action.
* The time elapsed between an action is requested and when the action is actually executed.

# User Tasks

The experiment has been splitted in two, one for daily basis tasks and the other for non-daily tasks.

## Task 1

The user is asked to Lower or Raise a random roller shutter.

### Results
* The mean time the user lasted perfoming the task in horizontal layout (B) is +42% more than in the crossed layout (A).
* The mean number of buttons pressed to perform the task in horizontal layout (B) is +51% more than in the crossed layout (A).

<p align="center"><img src="https://raw.githubusercontent.com/Mickyleitor/DomoticShutter/master/Docs/Figures/statistic_experiment1.jpg" height=300/></p>

## Task 2

The user is asked to switch on/off the sleep mode forever.

### Results
* The mean time the user lasted perfoming the task in horizontal layout (B) is +40% more than in the crossed layout (A).
* The mean number of buttons pressed to perform the task in horizontal layout (B) is +30% more than in the crossed layout (A).

<p align="center"><img src="https://raw.githubusercontent.com/Mickyleitor/DomoticShutter/master/Docs/Figures/statistic_experiment2.jpg" height=300/></p>

# Conclusion
The results throw an interesting data in which not only approve our main hypothesis but also improve its performance on non-daily basis tasks.

* The data consistently shows the user will take **~41% more** time with Horizontal layout compared to **crossed layout**. 
* There is a difference of at least **~30% more** times buttons pressed in layout (B) than in the **crossed layout**.

There are significatively differences in the mean number of buttons pressed comparing two experiments dropping from 50% to 30% comparing both layouts. This can be explained because in non-daily tasks where the users have to navigate through more complicated menus and on how the icons of the LCD is positioned, users will quickly assign the buttons below the icon in the horizontal layout and consecuently the performance between each layout are no longer so significant.

Summarizing the results, there is an **increased** performance according to the analyzed dependent variables in the **crossed layout**.